# Behavioral Story: Handling Ambiguous Requirements and Pushing for Observability

## Leadership Principles Demonstrated
- Dive Deep
- Ownership
- Disagree and Commit
- Earn Trust
- Learn and Be Curious

---

# Situation

At my previous workplace, our engineering team was distributed across time zones.  
The manager operated from PST while most developers were based in India.

Because of this, requirements were often relayed indirectly. Senior developers would have late-night calls with the manager, collect requirements, and distribute tasks to the rest of the team the next day.

One project involved improving the performance of a **large monolithic WordPress application backed by a Postgres database**.

However, the client could **not provide access to the codebase, application logs, or database metrics** due to internal restrictions.

---

# Task

My responsibility was to **identify potential bottlenecks in the application and propose optimizations to improve performance**.

The challenge was that the system had **no observable telemetry available to the engineering team**.

---

# Actions

## 1. Attempted to Establish Observability

My first step was to request access to basic diagnostic information such as:

- application logs  
- database query metrics  
- codebase visibility  
- performance profiling data  

These requests were rejected because the client could not share this data.

---

## 2. Explored Database Optimization

During follow-up discussions, the manager mentioned that the application performed **heavy data transformations on Postgres**.

Based on this information, I suggested investigating:

- query execution plans  
- row scan patterns  
- indexing opportunities  
- query profiling tools  

However, since the team had **no database access**, these optimizations could not be validated.

---

## 3. Proposed Architectural Alternatives

Given the mention of heavy data transformations, I explored whether separating some workloads from the monolith could improve performance.

One idea was to use a workflow orchestration system like **Apache Airflow** to schedule and manage transformation pipelines, with outputs stored in analytical systems such as **BigQuery**.

This approach would allow complex data processing to run asynchronously instead of inside the request path.

However, the proposal was rejected due to **cost constraints**.

---

## 4. Consulted Subject Matter Experts

At this point I realized the problem might not be purely technical but **informational**.

To ensure I wasn't missing common optimization patterns, I consulted internal **web development SMEs** about typical WordPress performance issues.

They suggested several possibilities:

- caching layers  
- UI hydration improvements  
- database sharding  
- rate limiting  

However, all of these approaches depended on **knowing the actual system bottleneck**, which we still lacked.

---

# Decision Point

After exploring multiple potential solutions, it became clear that **every meaningful optimization required system visibility**.

Continuing to propose architectural changes without metrics or telemetry would mostly be **guesswork**.

At that point, I communicated to the manager that it was **not a good use of engineering bandwidth to continue designing speculative solutions without evidence of the bottleneck**.

I recommended that we:

1. Pause further optimization proposals.
2. Request minimal observability data from the client (logs, query statistics, or performance metrics).
3. Resume analysis once diagnostic data was available.

---

# Result

Due to budget constraints during the COVID period, the client eventually **paused the project** before additional telemetry could be shared.

However, the discussions helped clarify that the main blocker was **lack of observability rather than lack of optimization strategies**.

---

# Lessons Learned

This experience reinforced several important engineering principles.

### 1. Observability Before Optimization

Performance work should always begin with **metrics, logs, tracing, or profiling**.  
Without visibility into the system, architectural proposals can easily become speculative.

---

### 2. Clarify Constraints Early

When requirements are ambiguous, it is important to **identify what information is available before committing to solution exploration**.

---

### 3. Protect Engineering Bandwidth

Part of ownership is recognizing when additional analysis will not produce better answers without better data.

In such cases, it is better to **pause work and request the right inputs** rather than continue generating speculative designs.

---

# How This Changed My Approach

Since then, whenever I work on performance-related tasks, I follow a simple sequence:

1. Establish observability
2. Measure system behavior
3. Identify bottlenecks
4. Propose targeted optimizations

This approach ensures that performance improvements are **evidence-driven rather than assumption-driven**.

---

# Behavioral Questions This Story Can Answer

- Tell me about a time you disagreed with a stakeholder.
- Tell me about a time you worked with ambiguous requirements.
- Tell me about a time you had to push back on a request.
- Tell me about a time you demonstrated ownership in a difficult situation.
- Tell me about a time you had to dive deep to solve a problem.

---