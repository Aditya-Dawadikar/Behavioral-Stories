# 🧾 BigQuery Consistency Issue

## 📌 Problem Summary

We built a batch-processing pipeline where final outputs were stored in **Google BigQuery**.

Later, a new requirement emerged:

* Client wanted **real-time visibility into processing status**
* This required **incremental updates (counters / partial states)**

System started showing:

* Inconsistent API responses
* Missing / stale status updates
* No errors, hard to reproduce

---

## ⚠️ Root Cause

### 1. Implicit Requirement Miss

Initial requirement:

* Store **final processed data** → BigQuery (✅ valid)

Missed requirement:

* Track **intermediate transactional state**

👉 This came **late**, after system was already built.

---

### 2. Architectural Mismatch

We extended BigQuery usage to:

* Increment counters
* Update status row-by-row

This turned it into a **transactional store**, which it is not.

---

### 3. Streaming + Status Tracking = Failure

* Streaming inserts used for incremental updates
* Reads expected **immediate correctness**

Reality:

* BigQuery is eventually consistent for streaming
* Different queries saw different states

---

## 💥 Why It Didn’t Fail Initially

* Only **final writes** → no issue
* No read-after-write dependency

💡 Issue appeared only when:

* We introduced **continuous state tracking**
* Required **strong consistency**

---

## ✅ Solution

![bigquery](./diagrams/bigquery_streaming_vs_batch_load.png)

Since migration to OLTP (e.g., Postgres) wasn’t feasible:

We adapted to BigQuery’s strengths:

### New Flow:

1. Intermediate states written → JSON files
2. Stored in **Google Cloud Storage**
3. Batch loaded into BigQuery

### Outcome:

* Atomic updates
* Consistent reads
* Stable APIs

---

## 🧠 Key Insight

> The system didn’t fail because of BigQuery.
> It failed because **we changed the problem (analytics → transactions)** without changing the architecture.

---

## 📊 Final Learning

1. Always ask:

   * “Do we need **intermediate state visibility**?”

2. Watch for:

   * Late-stage requirement shifts
   * Especially from **batch → real-time**

3. Design rule:

   * BigQuery = **final state / analytics**
   * Not **live state tracking**

---

# 🎤 Interview Version (clean, sharp)

Initially, we only stored final results in BigQuery, which worked fine. Later, the client asked for real-time status tracking, which required incremental updates.

We missed that this effectively introduced a transactional requirement. I used streaming inserts to update status row-by-row, but BigQuery is eventually consistent, so APIs started returning inconsistent results.

Since we couldn’t change the database, we switched to batch ingestion via GCS. That aligned with BigQuery’s design and fixed the issue.
