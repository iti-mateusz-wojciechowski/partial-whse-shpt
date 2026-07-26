# Partial Whse. Shpt.

Create **partial Warehouse Shipments and Warehouse Receipts** from Sales Orders and Sales Return
Orders in Microsoft Dynamics 365 Business Central.

Companion sample for the article
[How do I create a Partial Warehouse Shipment in Business Central?](https://bc-workshop.com/blog/partial-warehouse-shipment-in-business-central).

| | |
|---|---|
| Target Business Central version | 27.0.0.0 (runtime 16.0) |
| Publisher | BC Workshop |
| App version | 1.0.0.0 |
| Object ID range | 50000–50100 |
| Dependencies | none (base application only) |
| Licence | MIT |

## The problem

On a WMS location, standard Business Central always pulls the **full outstanding quantity** of every
sales line into the warehouse document created by **Create Warehouse Shipment**. Many businesses treat
a warehouse shipment as a single physical transport — one truck, one container — which may cover only
part of an order, or only part of an order line.

Standard Business Central offers one workaround: delete lines from the warehouse shipment and run
**Create Warehouse Shipment** again, which produces a new document for whatever is not yet covered.
That splits an order across documents **per line**. It cannot split a single line — for that you must
first split the sales line itself.

## What this extension adds

Sales lines already carry **Qty. to Ship**, which controls how much is posted. This extension adds the
equivalent concept for warehouse document *creation*, so the user decides up front how much of each
line goes onto the warehouse document.

Four new editable quantity fields and two new FlowFields on **Sales Line** (table 37):

| Field ID | Field | Purpose |
|---|---|---|
| 50000 | `Qty. to Ship (Whse.)` | How much of the line goes onto the next **Warehouse Shipment** |
| 50001 | `Qty. to Ship (Whse.) (Base)` | Same, in base unit of measure |
| 50002 | `Return Qty. to Receive (Whse.)` | How much of the line goes onto the next **Warehouse Receipt** |
| 50003 | `Ret. Qty. to Rec. (Wh.) (Base)` | Same, in base unit of measure |
| 50004 | `Return Whse. Out. Qty.` | FlowField: outstanding quantity already on warehouse receipt lines |
| 50005 | `Return Whse. Out. Qty. (Base)` | Same, in base unit of measure |

Fields 50004 and 50005 exist because the base application ships `Whse. Outstanding Qty.` for the
outbound side but has no inbound equivalent for sales return orders.

The two editable fields are surfaced on **Sales Order Subform** and **Sales Return Order Subform**,
directly after the standard `Qty. to Ship` and `Return Qty. to Receive` fields.

## How it works

Everything is done with event subscribers; no base-application objects are modified.

| Concern | Subscribed event | Object |
|---|---|---|
| Default the new fields like the standard ones | `Sales Line.OnAfterInitQtyToShip`, `OnAfterInitQtyToShip2`, `OnAfterValidateEvent` for `Location Code` and `Quantity` | codeunit 50001 `BCW Ev Sales Line` |
| Skip a sales line whose new quantity is zero | `Sales Warehouse Mgt..OnBeforeCheckIfSalesLine2ShptLine` / `OnBeforeCheckIfSalesLine2ReceiptLine` | codeunit 50000 `BCW Ev Sales Warehouse Mgt.` |
| Write the partial quantity onto the warehouse line | `Sales Warehouse Mgt..OnFromSalesLine2ShptLineOnBeforeCreateShipmentLine`, `OnSalesLine2ReceiptLineOnBeforeUpdateReceiptLine` | codeunit 50000 `BCW Ev Sales Warehouse Mgt.` |
| Re-initialise the fields after a warehouse header is created | `Get Source Doc. Outbound.OnAfterCreateWhseShipmentHeaderFromWhseRequest`, `Get Source Doc. Inbound.OnAfterCreateWhseReceiptHeaderFromWhseRequest` | codeunits 50002 / 50003 |
| Restore the quantity when a warehouse line is deleted | `Warehouse Shipment Line.OnAfterDeleteEvent`, `Warehouse Receipt Line.OnAfterDeleteEvent` | codeunits 50005 / 50004 |

`Sales Warehouse Mgt.` (codeunit 5991) is the base-application seam that connects sales lines to
warehouse lines, which is why most of the interesting logic subscribes there.

### Defaulting follows Sales & Receivables Setup

`InitQtyToShipReceiveWhse()` on the table extension honours **Default Quantity to Ship**: `Blank`
leaves the new fields at zero, `Remainder` fills them with the outstanding quantity that is not
already covered by an existing warehouse document. Non-inventoriable items and non-WMS locations are
skipped.

### Assemble-to-order is accounted for

The subtlest part of the extension. When a sales line has a linked assembly order, the quantity that
may go onto the warehouse shipment must exclude what the assembly order still owes, and must never go
negative:

```pascal
if SalesLine.AsmToOrderExists(AssemblyHeader) then begin
    ATOWhseShptLineQty := AssemblyHeader."Remaining Quantity" - SalesLine."ATO Whse. Outstanding Qty.";
    ATOWhseShptLineQtyBase := AssemblyHeader."Remaining Quantity (Base)" - SalesLine."ATO Whse. Outstd. Qty. (Base)";
end;
TotalOutstandingWhseShptQty := Math.Max(SalesLine."Qty. to Ship (Whse.)" - ATOWhseShptLineQty, 0);
TotalOutstandingWhseShptQtyBase := Math.Max(SalesLine."Qty. to Ship (Whse.) (Base)" - ATOWhseShptLineQtyBase, 0);
```

### Validation

`OnValidate` on the editable fields rejects a quantity that exceeds what is still uncovered, raises a
collectible `ErrorInfo` carrying the offending `RecordId`, and blocks the field entirely on
non-inventoriable items and on locations that do not require warehouse handling.

## Installing

No dependencies beyond the base application. Clone, then build and publish with AL Language for
Business Central in VS Code (`Ctrl+Shift+B`, then `F5`), or install the packaged
`BC Workshop_Partial Whse. Shpt._1.0.0.0.app`.

Assign permission set **`BCW Permissions`** (permissionset 50000) to users who need the feature.

## Limitations

This is a demonstration sample published alongside a blog article, not a production-hardened app.

- **No automated tests.** There is no test app or test codeunit in this repository.
- **Sales only.** Purchase, transfer, and service documents are untouched; the same pattern would have
  to be repeated for each.
- **Warehouse pick, bin content, and cross-dock interactions are not exercised** beyond what the
  base-application events provide.
- **`Modify(false)` is used deliberately** in the warehouse-line delete subscribers (with `AA0214`
  suppressed) to avoid re-entrancy while the base application is deleting. That is a considered
  trade-off, not an oversight, but it does mean field validation does not re-run at that point.
- **Custom fields in the 50000 range on `Sales Line`** carry the usual per-tenant collision and
  upgrade considerations.

## File map

| Path | Object | Purpose |
|---|---|---|
| `Src/BCWSalesLine.TableExt.al` | tableextension 50000 `BCW Sales Line` | The six new fields, validation, and `InitQtyToShipReceiveWhse` |
| `Src/BCWSalesOrderSubform.PageExt.al` | pageextension 50000 | Surfaces `Qty. to Ship (Whse.)` on the sales order subform |
| `Src/BCWSalesReturnOrderSubform.PageExt.al` | pageextension 50001 | Surfaces `Return Qty. to Receive (Whse.)` on the return order subform |
| `Src/BCWEvSalesWarehouseMgt.Codeunit.al` | codeunit 50000 | Core logic: line suppression, partial quantity, assemble-to-order clamp |
| `Src/BCWEvSalesLine.Codeunit.al` | codeunit 50001 | Defaults the new fields alongside the standard ones |
| `Src/BCWEvGetSrcDocOutbound.Codeunit.al` | codeunit 50002 | Re-initialises after a warehouse shipment header is created |
| `Src/BCWEvGetSrcDocInbound.Codeunit.al` | codeunit 50003 | Re-initialises after a warehouse receipt header is created |
| `Src/BCWEvWarehouseReceiptLine.Codeunit.al` | codeunit 50004 | Restores quantity when a receipt line is deleted |
| `Src/BCWEvWarehouseShipmentLine.Codeunit.al` | codeunit 50005 | Restores quantity when a shipment line is deleted |
| `Src/BCWPermissions.PermissionSet.al` | permissionset 50000 `BCW Permissions` | Execute rights on all six codeunits |

## Licence

MIT — see [LICENSE](LICENSE).
