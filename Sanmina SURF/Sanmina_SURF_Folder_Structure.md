### **S – Situation**

We were building a browser-based reporting platform where users could organize reports into folders and subfolders.
Small team, and I was working on the backend design using Postgres. Folder navigation was a core feature.

---

### **T – Task**

I was responsible for designing a schema that supports:

* nested folder hierarchy
* fast listing of contents
* scalable performance as users grow

---

### **A – Action**

I designed the system using a **parent-child (adjacency list)** model:

* each folder stored a `parent_id` and an array of `child_ids`
* used **recursive SQL queries** to fetch subfolders

This worked fine initially. But I made a key mistake:

I chose this approach because I was familiar with recursive queries, not because I validated it against our actual access patterns. I had use a similar nested data retrieval on a NoSQL database before, so the idea was fresh in my mind and created a bias because I knew I could implement it fast.

As usage grew, folder traversal became expensive since:

* recursion was on a hot path
* Discussed the problem with the manager and we decided to add a hard limit of depth = 10 for nesting.
* Further optimized the perceived latency by prefetching multiple levels upto-3

---

### **R – Result**

* System worked for early users
* But at scale (hundreds → thousands users), it became a **performance bottleneck**
* Also, the depth limit was a **poor product decision**

No major incident, but clear design debt.

---

## 🎯 **What I Learned (most important part)**

* Don’t design around what you know — design around **access patterns and scale**
* Always ask:

  * what are the hot queries?
  * can this be simplified?

In this case, most operations were:

* “list everything under this folder”
* “check if something belongs under a path”

These could be modeled more simply.

---

## 🔁 **What I Would Do Differently**

I would use a **materialized path approach**:

* store full path per record
* use prefix-based indexed queries

This avoids recursive traversal and makes reads more predictable.

Also:

* I would avoid arbitrary constraints like depth limits
* and evaluate multiple models before committing

---

## 🔥 One-line punch (end strong)

> I learned that the best design isn’t the most powerful one I know, it’s the simplest one that fits the access pattern and scale.

---

If you say this cleanly, it lands really well.
If you ramble into SQL details, it falls apart.
