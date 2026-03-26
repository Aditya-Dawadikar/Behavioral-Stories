# BigQuery Consistency Issue

## 🧩 What was the requirement

* Store **final processed batch results** in Google BigQuery
* Later requirement:

  * Provide **real-time status tracking**
  * Show **progress of batch jobs (incremental updates)**
* Enable APIs to fetch **current processing state**

---

## ⚠️ What were the constraints

* BigQuery already chosen as primary storage (no migration possible)
* No prior experience with BigQuery internals (team-level gap)
* BigQuery is:

  * **OLAP system** (read-optimized)
  * **eventually consistent for streaming writes**
* System already deep into development when requirement changed
* Cost constraints → avoid duplicating infra (e.g., adding Postgres late)

---

## 🎯 What was the success metric

* Final processed data must reside in BigQuery
* Provide **accurate real-time status visibility** to client
* Ensure API responses are **consistent and reliable**

---

## 🧠 Situation

* Multiple microservices produced intermediate results
* Backend aggregated results into a **status table in BigQuery**
* Initially:

  * Only **final writes** → system worked fine
* Later:

  * Added **incremental updates (counters / status rows)**
  * Used **streaming inserts (row-by-row updates)**

---

## ❌ Error observed

* API responses were **inconsistent**

  * Sometimes returned updated data
  * Sometimes returned stale / missing data
* No errors in logs
* BigQuery console queries showed **correct data**
* Issue:

  * **non-deterministic**
  * **not reproducible after ~20–30 mins**

---

## 🔍 Root Cause Analysis

### Key observation

> System worked for final writes but broke when we introduced **real-time incremental updates**

---

### What we ruled out

* ❌ API bug (same query gave different results)
* ❌ Data corruption (console showed correct state)
* ❌ Infra/network issue

---

### Final diagnosis

> We treated BigQuery like a **transactional database**, but it is **eventually consistent for streaming writes**, causing inconsistent read-after-write behavior.

---

### Deeper technical reasoning

#### 1. Misuse of OLAP as OLTP

* BigQuery optimized for:

  * large batch reads
* Not optimized for:

  * row-level updates
  * transactional consistency

---

#### 2. Streaming buffer inconsistency

* Streaming inserts go into:

  * **temporary buffers**
* Not immediately visible across all query paths

👉 Result:

* Different queries → different snapshots

---

#### 3. Read-after-write assumption break

System assumed:

* write → immediately readable

Reality:

* write → **eventually visible**

---

#### 4. Why issue appeared late

* Initially:

  * only final writes → no dependency on immediacy
* After requirement change:

  * added **continuous state tracking**
  * required **strong consistency**

👉 Architectural mismatch surfaced

---

## ⚙️ Actions taken

### 1. Requirement re-evaluation

* Identified:

  * need for **incremental state tracking**
* Realized:

  * BigQuery not suitable for real-time updates

---

### 2. Switched write strategy

Instead of:

* row-by-row streaming updates

We used:

* batch ingestion via **Google Cloud Storage**

---

### 3. New ingestion flow

* Microservices → write JSON files
* Upload to GCS
* Trigger batch load into BigQuery

---

### 4. System alignment

* Matched system design to:

  * BigQuery’s **batch-oriented architecture**
* Removed dependency on:

  * immediate consistency

---

## 🚀 Outcome

* Eliminated inconsistent API responses
* Achieved **deterministic reads**
* Stabilized status tracking pipeline
* Maintained requirement:

  * final data in BigQuery

---

## 💥 Impact

* Fixed non-reproducible production issue
* Improved system reliability
* Avoided costly migration late in project
* Enabled predictable debugging and behavior

---

## 🧠 Key takeaway

> The issue wasn’t BigQuery failing — it was us changing the problem from **batch analytics to transactional tracking** without changing the architecture.

---

## 🔥 One-liner (for interviews)

> We used BigQuery for real-time status updates via streaming inserts, but it’s eventually consistent, so APIs returned inconsistent data. We fixed it by switching to batch ingestion and aligning with its OLAP design.
