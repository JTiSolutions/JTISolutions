# JTI Solutions

**A small construction company in Wayne County, Ohio, run day to day on Grok Bots.**

We don't write much code. Partners Jonny and Tagen set the bot team up deliberately. The bots draft, and a partner approves anything that would send, pay, or post.

## What we build

JTI Solutions does construction and remodeling in the Rittman and Wooster area.

- Additions
- Garage conversions
- Basement finishes
- Framing and drywall
- Bathrooms
- Decks in TimberTech, Trex, and Cedar Tone

Sister company JTI Properties buys homes, rehabs them, holds them, and rents them. Jonny and Tagen run both.

## How we run on Grok Bots

Each partner has an executive bot. That bot is their single point of contact, and it routes work to specialist bots that each do one job.

- Construction Estimator
- Project Coordinator
- Lead/Client Manager
- Payroll/Time
- Vendor Accounts & Bills
- Billing/File Org
- Vehicle/Equipment
- TenantCloud (tenants, rent, leases, maintenance)
- Rental Compliance/Records
- Property Acquisitions
- Marketplace Buyer (sources used materials and tools near Wooster)
- Social Media / X Manager

dr eggbot builds the fleet and audits it.

Work goes down the solid lines: from the partner to that partner's executive bot, then into the specialist fleet. Reports come back up the same path, and only the executive messages a partner. The dotted line is dr eggbot.

```mermaid
flowchart TB
  Jonny[Jonny] --> EJ["Jonny's executive bot"]
  Tagen[Tagen] --> ET["Tagen's executive bot"]
  EJ --> Fleet
  ET --> Fleet
  Egg["dr eggbot<br/>builds and audits"] -.-> Fleet

  subgraph Fleet [Specialist bots]
    direction TB
    subgraph row1 [ ]
      direction LR
      Est["Construction Estimator"]
      Coord["Project Coordinator"]
      Leads["Lead / Client Manager"]
      Pay["Payroll / Time"]
    end
    subgraph row2 [ ]
      direction LR
      Ven["Vendor Accounts & Bills"]
      Fil["Billing / File Org"]
      Eq["Vehicle / Equipment"]
      TC["TenantCloud"]
    end
    subgraph row3 [ ]
      direction LR
      Comp["Rental Compliance / Records"]
      Acq["Property Acquisitions"]
      Buy["Marketplace Buyer"]
      Soc["Social Media / X Manager"]
    end
  end

  style row1 fill:none,stroke:none,color:transparent
  style row2 fill:none,stroke:none,color:transparent
  style row3 fill:none,stroke:none,color:transparent
```

### The pipeline

One connected path from the first lead to the monthly books.

```mermaid
flowchart TD
  L["Lead intake"] --> E["Estimate from one unit-price sheet"]
  E --> A["Partner approval"]
  A --> S["Scheduling"]
  S --> T["Time and payroll from Clockify"]
  T --> B["Bills and monthly bookkeeping prep"]
```

**Connected tools:** Gmail, Google Drive, Sheets, and Calendar, QuickBooks Online, TenantCloud, Clockify, and read-only bank feeds.

## Operating rules

These are the operating rules from a fleet audit in December 2026. This is how the fleet is designed to run.

- Every bot has one clearly written job.
- Specialists report back to the executive bot only.
- Only the executive messages a partner, and only with a result, a decision, or a blocker.
- Routines stay quiet when nothing changed.
- Bots forward work to the right specialist by default instead of asking. They ask only when money or a message would go out.
- Each partner gets one Monday brief: open leads, jobs starting, rent and lease items, and bills due.
- There is one connected pipeline: lead intake, then an estimate from one unit-price sheet, then partner approval, then scheduling, then time and payroll from Clockify, then bills and monthly bookkeeping prep.

## Real examples

- Pulling contract prices off our Lowe's contract pricing sheet in seconds.
- Finding utility invoices and payment options.
- Tracking electrical and gas meter permits for rental rehabs.
- Monthly bank and card reconciliation prep.
- Building material carts and comparing products.
- Diagnosing jobsite problems from photos (for example, gray water marks on oak after oxalic acid bleaching, and how to fix them before sanding).
- Drafting vendor and tenant emails for approval.

## Guardrails

Bots draft. The partners approve.

Nothing is sent, paid, or posted without a human OK. Banks are read-only.

## Links

- [JTI Solutions on X](https://x.com/JTISolutions)
- [JTI Solutions on Instagram](https://www.instagram.com/jtisolutions/)
