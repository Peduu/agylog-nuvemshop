# Nuvemshop Integration — AgyLog

> **Live Admin Panel:** [rastreamento.agylog.com.br/nuvemshop/admin](https://rastreamento.agylog.com.br/nuvemshop/admin/main)

E-commerce order tracking integration between **Nuvemshop** stores and the **AgyLog** logistics network, with an admin panel for operational management.

---

## What It Does

AgyLog serves e-commerce merchants who ship through the Nuvemshop platform. This system:

- **Automatically imports** orders from Nuvemshop stores via API
- **Syncs shipment status** in real time between AgyLog's TMS and the merchant's store
- **Admin panel** for the AgyLog operations team to manage stores, monitor sync health, and handle exceptions
- **Customer-facing tracking** embedded directly into the merchant's Nuvemshop store

---

## Companies Served

| Company | Role |
|---|---|
| **AgyLog** | Logistics network — operates the tracking and delivery infrastructure |
| **CorelliLog** | Franchise network executing the deliveries |
| **Nuvemshop merchants** | E-commerce stores whose orders are shipped via AgyLog |

---

## Stack

`Python · Flask · Gunicorn · Nuvemshop API · nginx · Linux VPS · Let's Encrypt`

**Infrastructure cost: R$ 0.00**

---

## My Role

Built the full integration from scratch: API authentication, webhook handling, order sync logic, status mapping between Nuvemshop and AgyLog's TMS, and the admin panel UI.

Development accelerated with an AI-assisted workflow (Claude Code), enabling rapid iteration on the API integration and sync logic.
