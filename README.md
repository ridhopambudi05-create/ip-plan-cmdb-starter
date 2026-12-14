# IP Plan & CMDB Starter Template (Excel, Zero-Macro)

A lightweight, formula-only Excel workbook for tracking VLANs, IP assignments, and network hardware inventory in one place. Built for homelabs, small sites, and quick network audits when deploying a full IPAM (like NetBox or phpIPAM) is overkill.

![Network Inventory Dashboard](dashboard_preview.png)

## Download

Get the free `.xlsx` workbook ($0):
- **[Download on Gumroad](https://ridhopambudi.gumroad.com/l/ip-plan-cmdb-starter)**

## What's Inside (5 Tabs)

Only edit columns marked with a pencil icon (`✎`, teal header). All other columns update automatically using native Excel formulas (no macros or VBA).

| Tab | Purpose | Auto-Calculated / Checks |
| :--- | :--- | :--- |
| **README** | Quick-start rules and column conventions | Color & editability legend |
| **Dashboard** | High-level network health overview | Total VLANs, IP entries, devices, IP issues/dups, warranty alerts, utilization & status charts |
| **VLAN** | Subnet and VLAN registry (e.g., `10.10.10.0/24`) | `IPs Used`, `Usable Hosts` (from CIDR), and `Utilization %` |
| **IP_Plan** | Per-IP assignment (`fw-01`, `core-sw-01`, etc.) | Auto-fills `VLAN Name` & `Subnet` via `INDEX/MATCH`; `Check` column flags duplicates or malformed IPs |
| **Devices** | Hardware CMDB (asset tag, vendor/model, serial, rack, warranty) | Cross-checks `In IP Plan?` and flags `Expired` or `Expiring <= 90 days` warranties |

## Who This Is For

- Homelabbers outgrowing text notes or scattered spreadsheets
- Network/NOC engineers needing a clean handover or audit sheet for small sites
- Anyone who wants basic IPAM + warranty tracking without spinning up a database or container

## Feedback & Feature Requests

If you hit a formula edge case (for example, specific CIDR masks) or want additional device types/columns, feel free to open a GitHub Issue.
