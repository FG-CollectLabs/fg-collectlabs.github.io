---
title: "Architecture"
---

## System Data Flow

```mermaid
graph TD
    subgraph mi ["📈 Market Intelligence"]
        SA["sellthrough-analyzer<br/><small>Python · Polars · DuckDB · GH Actions</small>"]
        MTB["market-tracker-backend<br/><small>Go · PostgreSQL · BigQuery · GCS</small>"]
        EVC["ev-calculator<br/><small>Go · HTTP client</small>"]
    end

    subgraph ct ["🃏 Card Tools"]
        IH["fg-image-host<br/><small>Go · GCS</small>"]
        CIDB["card-identifier-backend<br/><small>Go · PostgreSQL · pHash · OCR</small>"]
        CIDF["card-identifier-frontend<br/><small>Vite · TypeScript</small>"]
        SLF["slab-cracker-frontend<br/><small>Vite · TypeScript · Canvas</small>"]
        SLE["slab-cracker-extension<br/><small>Chrome MV3 · TypeScript</small>"]
    end

    subgraph inv ["📦 Inventory"]
        CIB["card-inventory-backend<br/><small>Go · PostgreSQL · BigQuery</small>"]
    end

    subgraph infra ["⚙️ Infrastructure"]
        TERRA["fg-collectlabs-infra<br/><small>Terraform · GCS · BigQuery · Proxmox</small>"]
    end

    SA -->|weekly metrics| MTB
    MTB -->|price oracle HTTP| EVC
    MTB -->|pricing data| CIB

    IH -->|scan images| CIDB
    CIDF --> CIDB
    CIDB -->|scan results| CIB

    SLF <-->|postMessage bridge| SLE

    TERRA -.->|provisions| MTB
    TERRA -.->|provisions| CIB
    TERRA -.->|provisions| IH
```

## Service Deployment Map

| Service | Stack | Host | Status |
|---|---|---|---|
| `market-tracker-backend` | Go, PostgreSQL, BigQuery | Proxmox LXC → Cloud Run | scaffolding |
| `sellthrough-analyzer` | Python, Polars, DuckDB | GitHub Actions weekly | scaffolding |
| `ev-calculator` | Go | Proxmox LXC → Cloud Run | active |
| `card-identifier-backend` | Go, PostgreSQL | Proxmox LXC (192.168.86.198) | active |
| `card-identifier-frontend` | Vite/TS | GH Pages / static | active |
| `slab-cracker-frontend` | Vite/TS | GH Pages / static | active |
| `slab-cracker-extension` | Chrome MV3 | Chrome Web Store (pending) | active |
| `card-inventory-backend` | Go, PostgreSQL | Proxmox LXC → Cloud Run | scaffolding |
| `fg-image-host` | Go, GCS | Proxmox LXC / Docker | active |
| `fg-collectlabs-infra` | Terraform | GCP + Proxmox | scaffolding |
| `ws-set-analysis` | Python, Claude API | local on-demand + GH Pages | planning |

## Storage Layers

| Layer | Technology | Used By |
|---|---|---|
| OLTP | PostgreSQL (Proxmox) | market-tracker, card-identifier, card-inventory |
| Analytics | BigQuery | sellthrough-analyzer, market-tracker, card-inventory |
| Object storage | GCS | market-tracker exports, scan images, listing photos |
| Local cache | Parquet (Hive-partitioned) | sellthrough-analyzer development |
