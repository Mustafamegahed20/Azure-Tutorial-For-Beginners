# Azure Tutorial For Beginners — 2025 Step-by-Step Guide

A complete fundamentals guide to **Microsoft Azure for Data Engineering**. This guide walks you from absolute zero — what the cloud even *is* — through the core data services you need to land and grow an Azure data role in 2025. Every concept is paired with the practical, hands-on steps to reproduce it in the Azure Portal.

---

## Table of Contents

1. [Why Learn Azure](#1-why-learn-azure)
2. [What Is Cloud Computing?](#2-what-is-cloud-computing)
3. [Data Centers, Servers & On-Demand Resources](#3-data-centers-servers--on-demand-resources)
4. [Types of Cloud Services: IaaS vs PaaS vs SaaS](#4-types-of-cloud-services-iaas-vs-paas-vs-saas)
5. [Fault Tolerance & Data Availability Zones](#5-fault-tolerance--data-availability-zones)
6. [Data Redundancy Policies: LRS, ZRS, GRS, GZRS](#6-data-redundancy-policies-lrs-zrs-grs-gzrs)
7. [Creating a Free Azure Account](#7-creating-a-free-azure-account)
8. [Azure Portal Overview & Resource Hierarchy](#8-azure-portal-overview--resource-hierarchy)
9. [Data Formats: Structured, Semi-Structured, Unstructured](#9-data-formats-structured-semi-structured-unstructured)
10. [Azure SQL Database — Structured Data](#10-azure-sql-database--structured-data)
11. [Azure Cosmos DB — Semi-Structured / NoSQL Data](#11-azure-cosmos-db--semi-structured--nosql-data)
12. [Azure Storage Account & Data Lake — Unstructured Data](#12-azure-storage-account--data-lake--unstructured-data)
13. [Azure Table Storage — Non-Relational Data Hands-On](#13-azure-table-storage--non-relational-data-hands-on)
14. [Azure Data Factory — ETL Pipelines](#14-azure-data-factory--etl-pipelines)
15. [Azure Databricks — Data Transformation with Spark](#15-azure-databricks--data-transformation-with-spark)
16. [Real-Time Data Processing: Event Hubs & Stream Analytics](#16-real-time-data-processing-event-hubs--stream-analytics)
17. [Azure Synapse Analytics — Data Warehousing](#17-azure-synapse-analytics--data-warehousing)
18. [Learning Roadmap & Summary](#18-learning-roadmap--summary)

---

## 1. Why Learn Azure

Azure demand in the data space is growing rapidly, and supply of skilled engineers is still limited — which makes it a strong career opportunity. The model is simple supply-and-demand: companies are actively hiring for Azure data roles, and an engineer who can operate confidently across Azure's data services stands out.

This guide is useful whether you are:
- **Brand new to Azure** — it starts from zero.
- **Already using Azure day-to-day** — most people only touch one or two services; this broadens your depth across the full data stack.

**Prerequisites:**
- A laptop or PC with a stable internet connection.
- An Azure account (free account creation covered in [Section 7](#7-creating-a-free-azure-account)).
- Willingness to learn and practice hands-on.

---

## 2. What Is Cloud Computing?

### The core idea: a central place to store and access data

**Cloud is a central location to store data that you can access from anywhere, at any time, over the internet.**

Consider the problem it solves. If you store data only on your personal laptop, you can access it only when you have that laptop physically with you. On vacation in another city or country, the data is unreachable unless you carried the machine. The cloud removes that constraint: put your data in the cloud, and you reach it from anywhere with an internet connection.

### Beyond storage: cloud *computing*

The cloud is not only storage. The same "access from anywhere" principle applies to **computing resources** — CPU, RAM, processing power, an operating system.

**Real-life analogy:** A video editor needs a high-spec machine — powerful CPU, lots of RAM, large storage. If they're away from their own powerful laptop, the old options were to buy a new high-end machine or go without. Cloud computing offers a third option: rent a machine with exactly the specs you need, accessible over the internet, and pay **only for the time you use it.**

### Pay-As-You-Go

This is the foundational billing model across all major clouds. You can request, for example:
- A high-performance processor
- 32 GB RAM
- Windows 11 or macOS
- 1 TB storage

The cloud provider provisions a virtual machine matching that request, gives you access over the internet, and charges you only for the services you consume, only while you use them. Need it for 2 months? Pay for 2 months. Then pause or stop.

> **Note on terminology:** Throughout this guide, "Azure" and "cloud" are used interchangeably — Azure is simply *the cloud provider*.

---

## 3. Data Centers, Servers & On-Demand Resources

### Why organizations move to the cloud

Imagine a startup setting up its IT department. They estimate needing ~50 developer-grade laptops (high CPU, high RAM). Their only traditional option is to buy all 50 outright. But demand fluctuates:
- Q1 might need only **20** machines.
- A high-season sale might need **80** machines.

Buying a fixed 50 machines means either wasted capacity or shortfall, plus inconsistent processing requirements. Instead, the owner goes to a cloud provider, requests 50 machines with chosen configurations, and can **pause, resume, scale up, or scale down** on demand.

### How the provider delivers this

Behind every cloud resource are **data centers** containing **remote physical servers**. When you request a virtual machine or 1 TB of storage, the provider configures it on these remote servers and gives you access via **endpoints**, which you reach over the internet.

The three major cloud providers are:
- **Azure** (Microsoft)
- **AWS** (Amazon)
- **GCP** (Google)

### The simplest definition

> **A cloud provider is a way to provide on-demand computing resources.**

Because providers operate huge data centers full of servers, they can easily upscale or downscale to match your demand.

### Is the data safe?

Data centers maintain extremely high physical and virtual security — far beyond what an individual or small organization could manage. This is precisely why organizations trust them with sensitive data. (How the cloud handles *natural disasters* affecting a data center is covered next.)

---

## 4. Types of Cloud Services: IaaS vs PaaS vs SaaS

There are three major cloud service models, plus the traditional on-premises model. A key insight: because the service *types* are the same across providers, learning one cloud makes migrating to another easy — the fundamentals stay identical; only UI and naming conventions change.

### On-Premises (On-Prem)

Everything is built on **your own machines and servers**. You own the hardware and are responsible for *everything* — scaling, upgrades, attaching machines, generating IP addresses, connectivity. No cloud provider responsibility at all.

### The shared-responsibility spectrum

| Layer | On-Prem | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Data & information | You | You | You | You |
| Devices / PCs | You | You | You | You |
| Accounts & identities | You | You | You/Shared | You |
| Applications | You | You | Shared | Provider |
| Network controls | You | You | Shared | Provider |
| Operating system | You | You | Provider | Provider |
| Virtualization | You | Provider | Provider | Provider |
| Physical hosts | You | Provider | Provider | Provider |
| Physical network | You | Provider | Provider | Provider |
| Physical data center | You | Provider | Provider | Provider |

### IaaS — Infrastructure as a Service

Azure provides **just the infrastructure**. A classic example is a **Virtual Machine**.

When you request a VM, Azure finds space on its physical servers, builds a machine with your requested configuration, runs it 24/7, and gives you an endpoint. After that, **upgrades, additions, and OS management are your responsibility.** You requested infrastructure; you manage everything on top of it.

What Azure manages: physical host, physical network, physical data center.
What you manage: data, devices, accounts/identities, applications, network controls, OS.

### PaaS — Platform as a Service

You request a **platform**, and responsibility is **shared** between you and Azure. A classic example is **Azure SQL Database**.

You no longer manage the OS or underlying infrastructure, but you still configure things like networking. For example, you can ask Azure to make your application's endpoint **public** (accessible to everyone) or **private** (restricted to you and your team). You direct *what* to do; Azure implements it.

### SaaS — Software as a Service

You manage **almost nothing** — just your data, your own devices, and your accounts/identities. Everything else (upgrades, storage, configuration) is handled by the provider.

A prominent example is **Microsoft Fabric**: no worrying about upgrades, data configurations, or storage. You handle accounts and the machines you access it from. This fully-managed model is increasingly the direction of modern data platforms.

---

## 5. Fault Tolerance & Data Availability Zones

What happens if a data center is damaged by a natural disaster? Azure ensures **fault tolerance** through layered replication.

### Replication across data centers

When you request a resource (VM, SQL DB, etc.), there are real physical servers behind it in a **primary data center**. Azure can create **replicas** of that resource in a **second** and even a **third** data center — typically located at least a few kilometers apart.

- Primary data center goes down → use the second.
- Second goes down → use the third.

### Availability Zones

If an entire **zone** (e.g., a whole city) is affected, Azure provides **Availability Zones**. Your workload can fail over to a different zone (e.g., Zone B) that is connected to the original zone.

### Region Pairs

If an entire **region** is affected (a very large-scale event — a country typically has only three to four regions), Azure provides **Region Pairs**: replicas of your data and resources are maintained in another paired region.

### The result

These layers of redundancy let Azure offer availability up to **99.995%**.

> You generally don't pay for replication you don't request — you choose a redundancy policy based on how critical your data is and pay accordingly (see next section).

---

## 6. Data Redundancy Policies: LRS, ZRS, GRS, GZRS

Azure offers four storage-redundancy policies. Each increases protection — and cost.

### 1. LRS — Locally Redundant Storage (cheapest)

Creates **three copies** of your data **within a single data center**, distributed across different **racks** (shelves that hold servers). If a few racks fail (e.g., due to heating issues or other reasons), your replicas in other racks keep you protected — no need to leave the data center.

- Copies: **3**, all within one data center.
- Also related to the concept of **availability sets** (note: *availability sets*, not *availability zones*). LRS is the more common name.

### 2. ZRS — Zone-Redundant Storage

If a whole data center fails, ZRS lets you fail over to the **next zone**. (For simplicity, assume one data center per zone, though multiple data centers per zone now exist due to land constraints.)

- More expensive than LRS — you gain zone-level protection.

### 3. GRS — Geo-Redundant Storage (tricky one)

GRS creates **LRS within the region** (3 copies in one data center), **and** replicates **3 more copies** into a **different region's** data center.

- No zones involved — just: one region/one data center → connected to → a second region/second data center, each holding 3 copies.
- More expensive than ZRS.

### 4. GZRS — Geo-Zone-Redundant Storage (most secure & most expensive)

Combines geo + zone redundancy:
- In the **primary region**: 3 copies distributed across **different zones**.
- In the **secondary region**: 3 copies (in a data center).

This is the most secure replication option.

| Policy | Copies | Scope | Relative Cost |
|---|---|---|---|
| **LRS** | 3 | Single data center (across racks) | Cheapest |
| **ZRS** | 3 | Across zones in one region | Low–Mid |
| **GRS** | 3 + 3 | Two regions (data center → data center) | Higher |
| **GZRS** | 3 (zones) + 3 | Primary across zones + secondary region | Most expensive |

> 💡 **Interview tip:** These policies map directly to the cost a company bears. Data engineers are expected to understand them even when a data architect designs the overall solution.

---

## 7. Creating a Free Azure Account

1. Search **"Azure free account"** on Google and open the first link.
2. Click **Try Azure for free** (you'll now recognize the **pay-as-you-go** wording).
3. Enter your **Microsoft account** (an Outlook account works). Create one if needed.
4. Click **Next**, fill in your name, details, and address, then click **Sign up**.
5. You'll be asked for **personal details and card details**.

> **About card details:** You are **not** charged for free services. The card simply **verifies your identity**. Azure provides **$200 USD of credit to use within 30 days**. After 30 days, services are nullified — **no automatic charge**. You may optionally upgrade to pay-as-you-go later, but it's entirely your choice.

---

## 8. Azure Portal Overview & Resource Hierarchy

Go to **portal.azure.com** and sign in with your Azure account email.

### Homepage tour

- **Recent** and **Favorites** tabs — self-explanatory.
- The **ellipsis / "Create a resource"** menu is your go-to area, though in practice you'll mostly use the **search bar** for 3–5 services.

### Key concepts

- **Resource** — *any* Azure service you use (a VM, an Azure SQL DB, a Data Lake) is called a resource. Just a fancy word for "service you're using."
- **Dashboard** — organize and collectively view resources by project (not a Power BI dashboard).
- **All Resources** — lists every resource you've created.
- **Resource Groups** — explained below.

### The Azure hierarchy

```
Tenant
  └── Subscription(s)
        └── Resource Group(s)
              └── Resource(s)
```

- **Tenant** — the top-level owner of the platform. In an organization, this maps to the email domain (e.g., `@company.com`). Azure automatically creates a tenant for your account.
- **Subscription** — separates billing and resources, typically by department (HR, IT, Finance, Marketing). It isolates one department's resources and bills from another's — essential for consultancies managing multiple clients.
- **Resource Group** — think of it as a **folder** that holds related resources (VMs, tables, SQL DBs, etc.).

### Other important portal areas

- **Microsoft Entra ID** — formerly **Azure Active Directory**. The single admin solution to manage all users, groups, service principals, external users, and access for the organization.
- **Monitor** — monitor your resources.
- **Cost Management + Billing** — manage spending. In startups you'll often wear multiple hats and handle this; in larger firms, architects usually own it.
- **Help + Support** — reach out to Microsoft when stuck.

### Creating your first Resource Group

1. In the search bar, type **Resource group**.
2. Click **+ Create**.
3. Name it (e.g., `Azure-Fundamentals`).
4. Click **Review + Create** → **Create** → **Go to resource**.

A new resource group is empty until you place resources in it.

---

## 9. Data Formats: Structured, Semi-Structured, Unstructured

Azure provides solutions for all three data formats.

### Structured Data

- Stored in **rows and columns** with a fixed **schema**, data types, and constraints.
- Lives in **SQL tables**.
- Was the dominant format before big data / cloud. Still central for **DBAs** and transactional systems, but less central for modern **data engineering** workloads.

### Semi-Structured Data

- Has **some** structure, but not fixed.
- Classic example: **JSON** with **key-value pairs**.
- Highly popular now — schema can evolve over time, yet the data is still queryable.

### Unstructured Data

- **No structure** — images, videos, audio, raw text.
- Increasingly important with the rise of **AI** and data science (e.g., text-to-image models like DALL·E, video summarization tools).

Azure makes it easy to work with all three through dedicated services, covered next.

---

## 10. Azure SQL Database — Structured Data

**Azure SQL DB** is the go-to service for structured data. It's very similar to MS SQL Server, MySQL, or PostgreSQL — the key difference is that it runs **on the cloud** instead of on-premises. It also handles big data efficiently, at a higher cost than semi/unstructured solutions.

### The three SQL deployment options

When you search **"SQL"** → **Azure SQL** (Microsoft), you get three choices:

| Option | Service Model | Best For |
|---|---|---|
| **SQL Virtual Machine** | IaaS | Migrations needing **OS-level access (100%)** — lift-and-shift ready; Azure installs SQL on a VM you fully control. |
| **SQL Managed Instance** | PaaS | Most migrations needing **~99%** of on-prem access without managing infrastructure. |
| **SQL Database** | PaaS | **Fresh use cases / new applications** — no lift-and-shift; you manage only the database, not the OS or infrastructure. |

> 💡 **Interview point:** SQL Database is PaaS — no infrastructure or OS-upgrade management. SQL VM is IaaS — full OS-level control.

### Hands-on: Create an Azure SQL Database

1. From your resource group, **+ Create** → search **SQL** → select **Azure SQL** → **SQL Database** → **Create**.
2. (Optional) Apply the free offer — a serverless database with free vCore hours and 32 GB storage.
3. **Database name** — requires a **server** first.
4. **Server** → **Create new**:
   - Server name (e.g., `azure-fundamentals`).
   - Keep the default region.
   - **Authentication method:** *Use both SQL and Microsoft Entra authentication*.
   - Create a **SQL admin login + password**.
   - **Set Microsoft Entra admin** → select your account → **Select**.
   - Click **OK**.
5. Enter the **database name** (e.g., `azure-fun-db`).
6. **Networking** tab — set **Connectivity method** to **Public endpoint**, then:
   - ✅ **Allow Azure services and resources to access this server**
   - ✅ **Add current client IP address**
7. **Security** — leave Microsoft Defender for SQL off (data isn't sensitive here).
8. **Additional settings** — default collation is fine. (*Collation* = the set of rules applied to the database.)
9. **Tags** — optional categorization.
10. **Review + Create** → **Create**. (Free tier shows ~$0; otherwise ~$5/month.)

> ⚠️ **If you hit connection errors later**, re-check the Networking boxes above — missing them is the most common cause of access failure.

### Hands-on: Query the database

1. Open the SQL **Database** (not the server) → **Query editor**. This is the online version of Azure Data Studio (no download needed). Alternatively, install **Azure Data Studio** locally.
2. Sign in with your SQL credentials.

**Create a table:**

```sql
CREATE TABLE sales (
    id INT,
    customer_id INT,
    sale_amount INT,
    customer_name VARCHAR(20)
);
```

Click **Run**, then **Refresh** to see the table.

**Insert data:**

```sql
INSERT INTO sales VALUES (1, 101, 1000, 'ABC');
INSERT INTO sales VALUES (1, 101, 1000, 'ABC');
INSERT INTO sales VALUES (1, 101, 1000, 'ABC');
```

**Query data:**

```sql
SELECT * FROM dbo.sales;
```

You'll see your structured rows and columns — identical in feel to on-prem SQL.

### Fixing a missed network setting

If you forgot a networking box: go to the **server** → **Networking** → **Public network access** → **Selected networks** → ensure **Allow Azure services and resources to access this server** is enabled.

### Clean up

Structured-data servers are relatively expensive. After learning, **delete the server**: open the server → **Delete** → type the server name to confirm → **Delete**. (Free-account users needn't worry about charges, but deleting unused resources is good practice.)

---

## 11. Azure Cosmos DB — Semi-Structured / NoSQL Data

**Azure Cosmos DB** is the one-stop service for **semi-structured / NoSQL** data. NoSQL means **"Not only SQL"** — i.e., **non-relational** data.

- **Azure SQL DB** → relational (structured) data.
- **Cosmos DB** → non-relational (semi-structured) data.

Cosmos DB is increasingly popular among software engineers building on Azure, and now includes data-engineering capabilities like **analytical containers / analytical workspace**.

### Cosmos DB APIs

When creating Cosmos DB (**+ Create** → search **Cosmos** → **Azure Cosmos DB** → **Create**), you choose an API:

**Recommended APIs:**

| API | Description |
|---|---|
| **Azure Cosmos DB for NoSQL** | The core/native API (formerly **Azure Core SQL**). Works with **documents / key-value pairs**, and lets you **query with familiar SQL**. |
| **Azure Cosmos DB for MongoDB** | A special type of the NoSQL API for apps written for MongoDB, where the **value of each key is stored as a JSON document**. |

**Other APIs:**

| API | Use Case |
|---|---|
| **for Table** | Fully managed table service (like Azure Table storage). |
| **for Apache Gremlin** | **Graph databases** — data linked as **nodes and relationships** (parent/child connections). |
| **for Apache Cassandra** | **Column-family** data — hierarchies of columns (e.g., a `customers` column containing `first_name` and `last_name` sub-columns). |
| **for PostgreSQL** | PostgreSQL-compatible workloads. |

### Key-value pairs (NoSQL API)

A basic entity stores **key** and **value** columns:

| Key | Value |
|---|---|
| id | 01 |
| name | ABC |

The **key** is always a key; the **value** can be a string, int, or even a full JSON document. When the value is a JSON document, you're effectively using the **MongoDB** style:

```json
{
  "customer1": { "id": "01", "name": "ABC" },
  "customer2": { "id": "02", "name": "XYZ" }
}
```

The standout feature of the **NoSQL API** is querying semi-structured key-value/JSON data with **SQL**:

```sql
SELECT * FROM table
```

### How data engineers use Cosmos DB — HTAP

Cosmos DB is typically populated by **DBAs / software developers** via **REST APIs**. Data engineers consume it as a **source**:

> **HTAP — Hybrid Transactional / Analytical Processing**: use Cosmos DB as a source → process the data → load it into a data warehouse.

In **Microsoft Fabric**, **database mirroring** can automatically mirror Cosmos DB into your data warehouse, where you then query it.

> ⚠️ **Quota note:** Creating a Cosmos DB account may be blocked by quota limits in some regions (Cosmos DB is expensive). If so, you can't create the account directly — but you can still practice non-relational data using **Azure Table Storage** (next sections), which handles semi-structured **and** unstructured data.

---

## 12. Azure Storage Account & Data Lake — Unstructured Data

The **Azure Storage Account** is the most popular service for **unstructured data** — and it's the foundation of **Azure Data Lake**.

### Ways to store unstructured data

- **Disks** — store data on a disk, like the disk on your PC.
- **Blobs** — the basis of **Azure Data Lake**. Storing data as blobs sets the groundwork for a data lake, which is built **on top of blob storage**.
- **Files** — store and share files like local folders (Local Disk C, D…).

### The four services inside a Storage Account

A single storage account gives you four data services:

1. **Containers** — your **Data Lake** (only appears as "Containers" when hierarchical namespace is enabled).
2. **File Shares** — central file repository, mountable to on-prem machines as a network/local disk.
3. **Queues** — messaging/real-time ingestion (FIFO), holding incoming packets/messages.
4. **Tables** — non-relational (key-value) storage.

### Hands-on: Create a Storage Account (Data Lake)

1. From your resource group → **+ Create** → search **Storage account** (Microsoft) → **Create**.
2. **Storage account name** — must be globally unique (e.g., `azurefunstorage1`).
3. **Redundancy** — choose **LRS** (cheapest) for learning.
4. **Advanced** tab → ✅ **Enable hierarchical namespace**.
   - This is the critical step that turns blob storage into a **Data Lake (Gen2)**, enabling **nested/hierarchical folders**. Without it, you can only have `Container → Blobs` with no nested folders.
5. **Access tier** — choose based on access frequency (see below).
6. **Networking** — enable public access (or disable + use a private endpoint for sensitive data).
7. **Data protection** — defaults are fine (e.g., soft-delete retention of 7 days).
8. **Review + Create** → **Create**. (This deploys in ~10 seconds.)

### Access Tiers

| Tier | Optimized For | Notes |
|---|---|---|
| **Hot** | **Frequent** reads/writes | Cheapest for frequent access. |
| **Cool** | **Infrequent** access (e.g., quarterly), backups | Lower storage cost than Hot. |
| **Cold / Archive** | **Rarely accessed**, long-term backup | Cheapest storage. ⚠️ Takes **hours/days to "warm up"** before data is readable — never use it for data you might need immediately. |

### Hands-on: Use the Data Lake (Containers)

1. Open the storage account → **Data storage** → **Containers**.
   - If you see **Blobs** instead of **Containers**, you didn't enable hierarchical namespace.
2. **+ Container** → name it `raw-data` → keep anonymous access **Private** → **Create**.
3. Open the container → **Add Directory** → e.g., `raw` → **Save**. (With hierarchical namespace, you can nest folders freely; plain blob storage cannot.)
4. Open the folder → **Upload** → choose a file (e.g., a `Netflix_titles.csv`). Any CSV works.

This demonstrates the power of a data lake: upload CSV/JSON/images/videos/PDFs with **no schema, no tables** required — then use the file directly.

### File Shares

For organizations running multiple VMs, **File Shares** act as a **central repository** for files. A manager uploads files to the share; team members access them. You can even mount the file share to an **on-prem computer**, where it appears as a local disk showing all uploaded content. Supports unstructured and semi-structured files (CSV, JSON, images, videos, PDFs).

### Queues

**Queues** are Azure's **messaging service** for **real-time data**. Sources like **IoT devices** or **sensors** continuously emit data as packets/messages. Queue storage **holds these messages in FIFO order** (first-in, first-out) so they can be consumed and processed downstream.

> In practice, **Azure Event Hubs** is more commonly used for continuous/real-time message ingestion (covered in [Section 16](#16-real-time-data-processing-event-hubs--stream-analytics)), but Queues come bundled with the storage account.

---

## 13. Azure Table Storage — Non-Relational Data Hands-On

**Tables** in the storage account let you store **semi-structured / non-relational** key-value data — conceptually similar to Cosmos DB.

### Hands-on: Create and use a Table

1. Storage account → **Tables** → **+ Table** → name it (e.g., `sales`) → **OK**.
2. To view/edit data, you **must** use **Storage browser** → **Tables** → select your table (you can't open it from the Tables blade directly).

### Core concepts

When you open a table entity, you'll see special columns:

- **PartitionKey** — the attribute used to **partition (distribute)** data across machines. Each distinct value forms its own partition. Example: partitioning on `category` creates separate partitions for `food`, `clothes`, `shoes`, etc.
- **RowKey** — acts as the **primary key within each partition** (not across the whole table). Two entities can share the same RowKey if they're in different partitions.
- **Timestamp** — auto-generated and managed by Azure when you insert an entity.

> **Primary key of the whole table = PartitionKey + RowKey** (a **composite key**). Their combination is always unique.
>
> **Rule:** RowKey must be unique *within each partition*; PartitionKey + RowKey must be unique *across the table*.

### Hands-on: Add entities (schema flexibility)

**Entity 1** — PartitionKey `food`, RowKey `1`, then **Add property**:

| Property | Type | Value |
|---|---|---|
| amount | int | 10 |
| subcategory | string | noodles |

Click **Insert**. Azure auto-adds the Timestamp.

**Entity 2** — PartitionKey `food`, RowKey `2`, amount `15`, and **omit** `subcategory` (leave it null). It still inserts.

**Entity 3** — PartitionKey `food`, RowKey `3`, amount `20`, and **delete the `subcategory` column entirely**. It **still inserts** — this is the power of NoSQL: each entity can have a **different schema**.

**Entity 4** — PartitionKey `clothes`, RowKey `1`, amount `10`, add a **new** property `size = M`. Inserts fine, even with a brand-new column.

### Duplicate-key error

Trying to insert PartitionKey `food` + RowKey `1` again **fails** — that composite key already exists. To reuse RowKey `1`, the PartitionKey must differ (or use a different RowKey within the same partition).

### Supported value types

`string`, `boolean`, `datetime`, `double`, `GUID`, `int64`, `binary`, and more. The one type **not** available here is **object (JSON)** — that requires **Cosmos DB** (MongoDB or NoSQL API). Note that Cosmos DB has a **PartitionKey** but **no RowKey**, yet the fundamentals are the same.

### Filtering / querying

Use **Add filter** to query, e.g.:

```
amount eq 10
```

This returns all records where amount equals 10. (Cosmos DB's NoSQL API additionally lets you run full `SELECT` SQL statements, which is why it's the more scalable solution — but Table storage filtering works well for many cases.)

---

## 14. Azure Data Factory — ETL Pipelines

A data engineer's primary job is **migrating data from one place to another** (plus transformations). **Azure Data Factory (ADF)** is the **ETL / data-migration** tool for exactly this — and it's **low-code / no-code**: you drag and drop to build pipelines while ADF handles the underlying code.

### Hands-on: Create a Data Factory

1. Resource group → **+ Create** → search **Data Factory** → name it (e.g., `adf-fun`; no underscores) → **Review + Create** → **Create**.
2. **Go to resource** → **Launch Studio** to open the Data Factory UI.

### Data Factory Studio overview

- **Author** — your canvas for building pipelines, datasets, data flows, Power Query, etc.
- **Monitor** — track pipeline runs, trigger runs, change data capture, integration runtimes, data-flow debug.
- **Manage** — linked services, integration runtimes, Microsoft Purview, Git configuration (GitHub or **Azure DevOps**, the most popular with Azure), **ARM templates**, triggers, global parameters, data flow libraries, credentials, and **Apache Airflow** (Microsoft is increasingly promoting Airflow, also in Fabric).

### Key building blocks

- **Linked Service** = a **connection** to a source or destination. (Just a fancy name for "connection.")
- **Dataset** = the actual **data within** that linked service (which specific file/table).
- **ARM Template** = the code behind your pipelines, used to **export/import and deploy** pipelines across environments.
- **Triggers** = run pipelines automatically (vs. running manually) — e.g., on a schedule.

### Hands-on: Build a Copy pipeline (raw → destination)

**Goal:** copy a CSV from the `raw-data` container to a new `destination` container in the same data lake.

**Prep:** In your storage account, create a second container named `destination`.

**In Data Factory Studio:**

1. **Author** → **Pipelines** → **⋯** → **New pipeline**.
2. From **Activities**, drag **Copy data** onto the canvas. (General tab → rename it, e.g., `copy-my-data`.)
3. **Source** tab → **+ New** dataset:
   - Choose **Azure Data Lake Storage Gen2** (⚠️ **not** Blob storage) → **Continue**.
   - Format: **DelimitedText (CSV)** → **Continue**.
   - Create the **Linked Service** → **+ New**:
     - Name it (e.g., `ls-datalake`).
     - Select your **storage account**.
     - **Test connection** → **Create**.
   - Name the dataset (e.g., `ds-source`) → **Browse** → select your CSV (e.g., `raw/Netflix_titles.csv`) → **OK** → **OK**.
4. **Sink** tab (sink = destination) → **+ New** dataset:
   - **Azure Data Lake Storage Gen2** → **Continue** → **CSV** → **Continue**.
   - Name it (e.g., `ds-sink`). Reuse the **existing linked service** (same data lake).
   - **Browse** → select the **`destination`** container. Optionally add a directory (e.g., `sync-data`) and/or filename. → **OK**.
   - Schema import: choose **None** (importing requires an interactive runtime; not needed here) → **OK**.
5. **Mapping** tab — skip (no type mapping needed here).
6. **Settings** tab — for **fault tolerance**, set the dropdown to **Skip incompatible rows**, and uncheck logging.
7. Click **Debug** to run the pipeline.

**Validate:** Once it shows **Succeeded**, check the `destination` container → `sync-data` folder → your copied CSV is there. A full copy pipeline built in ~5 minutes.

> ADF is far deeper than this demo (this is barely prerequisite-level). Mastering ADF effectively gets you **half of Synapse Analytics** (see [Section 17](#17-azure-synapse-analytics--data-warehousing)).

---

## 15. Azure Databricks — Data Transformation with Spark

After moving data with ADF, you **process/transform** it — often with **Azure Databricks**, because Databricks **manages your Spark clusters**.

### Why Spark, why Databricks

- **Spark** is the **OG of big data** — a **distributed computing engine/framework** that processes big data by distributing it across many machines. To run Spark, you create **Spark clusters**.
- **Databricks** adds a **management layer on top of Spark clusters**, handling cluster provisioning, scaling, and networking overhead. You just write **PySpark** code.

This is why Databricks is one of the most in-demand tools for big data: engineers get Spark's power without managing clusters, VMs, or networking themselves.

> Databricks is a **wide** topic — wider than ADF — and is best learned **in one continuous flow** rather than scattered videos. The original creator recommends a dedicated **"Azure Databricks Full Course"** for end-to-end mastery, including both modern and pre-modern architectures.

---

## 16. Real-Time Data Processing: Event Hubs & Stream Analytics

For **real-time streaming**, Azure provides **Event Hubs** (ingestion) and **Stream Analytics** (processing).

### The streaming sources

Real-time data sources include:
- **IoT devices**
- **Weather APIs**
- **Social media** feeds

These continuously emit data as **streams**.

### Azure Event Hubs

**Event Hubs ingests streaming data in real time** and **temporarily holds** it (for a configured retention period — days, not a year) until **consumers** read it.

- It's the **alternative to Apache Kafka** — Kafka holds data as **messages**; Event Hubs holds data as **events**. The mechanics are essentially the same. Event Hubs is effectively a **managed layer on top of Kafka**, so you get Kafka's benefits without the operational overhead.
- During real-time ingestion you might process thousands to millions of records; Event Hubs buffers them until consumed.

**Consumers of Event Hubs:**
- **Azure Stream Analytics** (best fit — low/no-code processing).
- **Azure Blob Storage / Data Lake** (push events to storage in near-real-time, then process with Databricks/Synapse/etc.).
- **Power BI** — only **via Stream Analytics** (not directly).

### Hands-on: Create an Event Hubs namespace

1. **+ Create** → search **Event Hubs** → **Create**.
2. **Namespace** name (e.g., `azure-fun`).
3. **Pricing tier** — the minimum starts around **$11 USD per throughput unit (TU)**. Set throughput units (~4) → roughly **$11+ USD**. (It's expensive — delete it after practicing.)
4. **Next** → TLS version (fine) → **Networking** (public access fine) → **Tags** → **Review + Create** → **Create**.

### Hands-on: Create a hub and ingest sample events

1. Open the namespace → create a **hub** (e.g., `onhub`):
   - **Partition count**: 1 (you can partition events for scale).
   - **Cleanup policy**: Delete.
   - **Retention hours**: e.g., 10 hours — Event Hubs **temporarily retains** events for this window until consumed.

> **Retention behavior:** When a consumer reads the data, events are **not** immediately removed (multiple consumers may exist). Events are removed only **after the retention period ends**.

2. Use the built-in streaming simulator: hub → **Data Explorer** → **Send events**.
   - Pick a **sample dataset** (e.g., **Weather data**, JSON):
     ```json
     { "country": "USA", "city": "New York", "date": "...", "temperature": 20, "humidity": 60 }
     ```
   - Click **Send** → "completed sending 1 event."
3. View ingested events: hub → **Data Explorer** → scroll → **View events**. You'll see a **sequence number** (starting at 0), timestamp, and **event body** (your data).
4. Send multiple: **Send events** → **Repeat send** → e.g., 10 events. Each JSON entity is treated as **one event** (sequence 0–10), each with its own event body. Content type is **JSON**, each with a **message ID** — exactly like Kafka messages.

### Clean up

Delete the namespace (it's costly): namespace → **Delete** → confirm with the namespace name → **Delete**. Deletion takes a few minutes to fully propagate.

### Azure Stream Analytics

**Stream Analytics** is a **low/no-code** processing tool that:
- Takes Event Hubs (or other streams) as a **source**.
- Applies **transformations**.
- Pushes results to a destination — **Cosmos DB**, **SQL DB**, or directly into **Power BI** reports.

This is the future of Azure real-time data engineering. (Stream Analytics is a vast topic in its own right.)

---

## 17. Azure Synapse Analytics — Data Warehousing

**Azure Synapse Analytics** is an **end-to-end data analytics solution** and was the primary tool for building Azure data-engineering solutions.

### The simple mental model

> **Synapse = ADF + Spark + SQL Data Warehouse**

More precisely:

```
Synapse Analytics = Azure Data Factory  (data integration / ETL)
                  + Synapse Spark Notebooks  (Spark processing)
                  + Dedicated SQL Pool  (data warehouse)
```

- **Why "Synapse Spark Notebooks" and not Databricks?** Databricks is owned by **Databricks** (a first-party service in Azure, but not owned by Azure). So Azure built its **own** Spark cluster management and **Spark notebooks** into Synapse.
- **SQL Data Warehouse** was **renamed** to **Dedicated SQL Pool**. Synapse later added **Serverless SQL Pool** as well.

### What this means for you

- If you're building something **new**, you can use **ADF features inside Synapse** — no need to create a separate ADF resource.
- If a company uses the common **ADF + Databricks** combo, you'll still use a standalone ADF.

**The leverage:**
- Master **ADF** → you've effectively mastered **~50%** of Synapse.
- Master **ADF + Databricks** → you've mastered **~75%** of Synapse. Only the remaining ~25% (Synapse-specific pieces, SQL pools) is left.

### SQL Pools — the data warehousing core

| Pool Type | Description |
|---|---|
| **Dedicated SQL Pool** | Formerly **SQL Data Warehouse** — provisioned, dedicated data-warehouse compute. |
| **Serverless SQL Pool** | Newer, on-demand querying — central to **Lakehouse** and **modern data-engineering** solutions, and in high demand. |

> To fully master data warehousing (both Dedicated and Serverless SQL Pools from scratch), the original creator recommends a dedicated **"Synapse Full Course"** (~4 hours).

---

## 18. Learning Roadmap & Summary

You now have both a **foundational base** and a **roadmap** across the Azure data stack.

### Concepts covered

- **Cloud fundamentals:** what the cloud is, cloud computing, pay-as-you-go, data centers & servers, on-demand resources.
- **Service models:** On-Prem, **IaaS**, **PaaS**, **SaaS** (+ shared responsibility).
- **Resilience:** fault tolerance, **Availability Zones**, **Region Pairs**, 99.995% availability.
- **Redundancy policies:** **LRS, ZRS, GRS, GZRS**.
- **Portal & hierarchy:** Tenant → Subscription → Resource Group → Resource; Entra ID; cost management.
- **Data formats:** structured, semi-structured, unstructured.

### Services covered

| Service | Purpose | Data Type |
|---|---|---|
| **Azure SQL Database** | Relational database | Structured |
| **Azure Cosmos DB** | NoSQL database (multi-API) | Semi-structured |
| **Azure Storage Account / Data Lake** | Blob/file/queue/table storage | Unstructured + others |
| **Azure Table Storage** | Key-value NoSQL store | Semi-structured |
| **Azure Data Factory** | Low-code ETL / data migration | All |
| **Azure Databricks** | Managed Spark transformations | Big data |
| **Azure Event Hubs** | Real-time ingestion (Kafka alt.) | Streaming |
| **Azure Stream Analytics** | Real-time processing | Streaming |
| **Azure Synapse Analytics** | End-to-end analytics & warehousing | All |

### The priority roadmap

**Must-do, in order:**
1. **Azure Data Factory** — your ETL backbone.
2. **Azure Databricks** — your Spark transformation engine.
3. **Azure Synapse Analytics** — data warehousing (Dedicated + Serverless SQL Pools).

**Secondary (real-time):**
- Azure Event Hubs
- Azure Stream Analytics

### Best practices reinforced throughout

- **Delete resources after practicing** (especially SQL servers and Event Hubs) — they're expensive.
- **Use the search bar** in the portal rather than hunting through menus.
- **Re-check Networking settings** if SQL connections fail.
- **Enable hierarchical namespace** to turn blob storage into a Data Lake.
- **Choose redundancy and access tiers** based on data criticality and access frequency to control cost.

---

*This guide was compiled from a beginner-to-fundamentals Azure data-engineering walkthrough. It is intended as a study reference and hands-on companion — provision resources on a free account, follow each section's steps, and delete resources when finished.*
