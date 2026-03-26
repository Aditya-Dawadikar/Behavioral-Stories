### **S — Situation**

“I was working on a reporting dashboard built on top of petabyte-scale data stored in Google BigQuery. The users were mostly non-technical, like business executives, but they needed the ability to generate custom reports through a UI.”

---

### **T — Task**

“My responsibility was to design a system that allowed flexible query generation while ensuring two things:
one, the UI remained responsive despite large datasets, and two, we prevented users from accidentally running very expensive queries, since BigQuery charges based on data scanned.”

---

### **A — Action**

“For the UI side, I introduced pagination and search with partial and fuzzy matching so we didn’t have to load large volumes of metadata at once.

For the query side, I built a query analysis layer. We parsed the user-generated queries, identified the tables involved, and fetched metadata from BigQuery. We also used BigQuery’s dry run API to estimate data scanned and execution cost.

We surfaced this information to users before execution and required explicit approval for expensive queries. Along with that, we added guardrails to encourage better query patterns, like using filters and avoiding full table scans.

To validate the approach, we ran performance tests on around 15–20 representative queries. We compared unoptimized queries with optimized ones generated through our system.”

---

### **R — Result**

“We observed up to 1.5x faster execution, and more importantly, reduced data scanned based on dry run estimates. Since BigQuery pricing is tied to scan size, this directly translated into cost savings.

The system made query costs visible to users and prevented accidental high-cost queries, while still keeping the flexibility of custom reporting.”

---

## 🎯 Closing Insight (optional but strong)

“The biggest takeaway for me was that when building systems for non-technical users on top of large-scale data platforms, you can’t rely on users to optimize behavior. You have to design the system with guardrails and cost awareness built in.”
