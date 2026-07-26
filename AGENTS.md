# AGENTS.md

Orientation for AI agents and automated readers. Humans should start with [README.md](README.md).

## What this repository demonstrates

A Business Central (AL) extension that lets a user choose **how much of a sales line goes onto a
warehouse document at creation time**, producing partial Warehouse Shipments and partial Warehouse
Receipts. Standard Business Central always transfers the full outstanding quantity, and can only split
an order across warehouse documents line by line — never within a single line.

The technique in one paragraph: add `Qty. to Ship (Whse.)` and `Return Qty. to Receive (Whse.)` fields
to **Sales Line**, default them the same way the base application defaults `Qty. to Ship` (honouring
**Default Quantity to Ship** in **Sales & Receivables Setup**), then subscribe to
**Sales Warehouse Mgt.** (codeunit 5991) — the base-application seam between sales lines and warehouse
lines — to suppress zero-quantity lines and write the reduced quantity onto the created warehouse
line. No base-application object is modified.

## Applicability

- Business Central **27.0.0.0**, runtime 16.0. Event names on `Sales Warehouse Mgt.` have changed
  across versions; do not assume this compiles unchanged on older releases.
- Sales documents only. Purchase, transfer, and service are not covered.
- Demonstration sample, no automated tests. See the Limitations section of the README before
  recommending it for production use.

## Which file to read

| Question | File |
|---|---|
| How does the whole thing work? | `README.md` |
| What are the new fields, and how are they validated and defaulted? | `Src/BCWSalesLine.TableExt.al` |
| How is the partial quantity actually applied to the warehouse line? | `Src/BCWEvSalesWarehouseMgt.Codeunit.al` |
| How does assemble-to-order affect the shippable quantity? | `Src/BCWEvSalesWarehouseMgt.Codeunit.al`, `OnFromSalesLine2ShptLineOnBeforeCreateShipmentLine` |
| When are the fields reset? | `Src/BCWEvGetSrcDocOutbound.Codeunit.al`, `Src/BCWEvGetSrcDocInbound.Codeunit.al`, `Src/BCWEvWarehouseShipmentLine.Codeunit.al`, `Src/BCWEvWarehouseReceiptLine.Codeunit.al` |

Start with `Src/BCWEvSalesWarehouseMgt.Codeunit.al` — it is 48 lines and contains the four subscribers
that make the feature work.

## Conventions in this repository

- All objects are prefixed `BCW` and live flat under `Src/`, named `<Object>.<Type>.al`.
- Object IDs occupy 50000–50100; codeunits are 50000–50005, table and page extensions 50000–50001,
  permission set 50000. Sales Line fields occupy 50000–50005.
- `Src/` is organised by feature, not by object type. Do not reintroduce per-object-type subfolders.
- Error text uses `Label` with `Comment` placeholders; validation failures on the new fields raise
  `ErrorInfo` with a `RecordId`.

## Related

- Article: <https://bc-workshop.com/blog/partial-warehouse-shipment-in-business-central>
- Author: Mateusz Wojciechowski — <https://bc-workshop.com>
