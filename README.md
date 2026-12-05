# Hardware POS

A point-of-sale system for a hardware store, where goods can be bought and sold in different units and owners need to reconcile stock and cash.

**Status:** Pilot-stage development; no production adoption claim. [Developer portfolio](https://abhishekadeepa.pages.dev/)

## What I built

- Product catalogue with multiple units, stock movements, and low-stock alerts.
- Purchases that update inventory and weighted-average cost, and sales that record invoices and payments.
- Daily cash closing that compares expected cash with the physical count and records what stays in the drawer for the next day.

## Architecture

High-level component view; not a deployment diagram.

![Logical architecture for Hardware POS](assets/architecture.svg)

<details>
<summary>Editable Mermaid source</summary>

```mermaid
flowchart LR
  U["Store operator"] --> A["CodeIgniter 4 web app"]
  A --> P["Purchases and sales"]
  P --> S["Inventory and stock movement records"]
  P --> R["Invoices and payments"]
  R --> C["Daily cash reconciliation"]
  F["Opening float and physical count"] --> C
  C --> D["Daily closing record"]
```

</details>

## Technical challenge

**Keep inventory and the drawer reconcilable.** Normalize purchases and sales into a base stock unit and keep the movement history. For cash closing, derive expected cash from cash movements, record the physical count separately and retain variances.

**Implemented:** inventory, purchases, sales and daily closing. **Tested:** the cash close was submitted and the saved result was verified after reload in an isolated demo. The card payment did not change expected cash.

## Engineering decisions

A CodeIgniter 4 application connects purchase and sale workflows to a relational inventory and payments database. Stock movement records show why a quantity changed. Cash closing records an expected and actual count separately so a discrepancy remains visible.

## Demo walkthrough

1. Create a fictional item sold by box and piece. Receive a purchase of two boxes at twelve pieces per box and check the stock movement.
2. Sell three pieces and compare the invoice, sale report, and quantity change.
3. Close the sample day with a small deliberate cash difference and show where it is recorded.

This documentation-only showcase excludes commercial source, installers, database exports, and real shop records.

## App preview

![Hardware POS daily cash closing with fictional data](assets/pos-cash-close.png)

Genuine app capture from an isolated fictional demo. The LKR 1,000 opening float and LKR 500 cash sale produced LKR 1,500 expected cash; the separate LKR 700 card sale did not change it. The LKR 1,480 count left a LKR 20 shortage. LKR 300 was retained and LKR 1,180 was removed.
