# Situation

During my internship, I worked on a team building a **BigQuery connector for Apache Flink** deployed on **Google Cloud Dataproc (Hadoop clusters)**.

The system worked correctly in the local environment but consistently failed when deployed to the cluster.

After investigation, the core issue was identified as:

> **Mismatch between local and cluster runtime environments**, specifically Java version and dependency compatibility.

- Dataproc clusters were primarily using **Java 8**
- Some dependencies were aligned with newer Java versions
- This caused **classpath conflicts and runtime failures**

Additionally, multiple dependencies required **different versions of the same libraries**, leading to **transitive dependency conflicts** during Maven builds.

---

# Problem

The team initially approached the issue using **trial-and-error**:

- upgrading/downgrading Java versions  
- modifying Maven dependencies  
- repeatedly rebuilding and deploying  

This effectively became an **unbounded search problem**, consuming time and cluster resources without a clear path to resolution.

---

# What I Would Do Differently Today

Over time, I developed a more structured approach to handling such problems.

---

## 1. Ensure Environment Consistency (Determinism First)

I would first ensure that the **local and cluster environments are identical**.

- Align Java versions between build and runtime  
- Standardize dependency resolution  
- Use **containerization (e.g., Docker)** if needed to guarantee consistency  

> This would eliminate “works locally but fails on cluster” scenarios.

---

## 2. Isolate the Problem Using Known Stable Components

Instead of directly integrating the BigQuery connector, I would first validate the setup using **well-supported connectors** such as:

- Kafka  
- Elasticsearch  

This helps answer:

- Is the issue with the **environment**?  
- Or with the **specific connector**?

> Early isolation would significantly reduce debugging time.

---

## 3. Introduce Structured Dependency Management

Rather than relying on trial-and-error, I would:

- Analyze **transitive dependencies** using tools like `mvn dependency:tree`  
- Apply **version locking** to ensure consistent builds  
- Identify and resolve **classpath conflicts explicitly**  

> This converts guesswork into targeted debugging.

---

## 4. Convert Trial-and-Error into a Structured Process

I would maintain a **compatibility matrix / experiment log** that tracks:

- dependency combinations tested  
- Java versions used  
- observed errors and behaviors  

This ensures:

- no repeated experiments  
- clear visibility into progress  
- faster convergence  

> Effectively turning an unbounded search into a **bounded, observable process**

---

## 5. Align Build and Runtime Systems Explicitly

I would ensure that:

- Maven build output matches cluster expectations  
- dependency packaging is compatible with cluster classpath behavior  
- no reliance on IDE-specific classpath configurations  

> Prevents discrepancies between IDE success and production failure.

---

# Key Lessons

### 1. Determinism > Trial-and-Error

Unstructured experimentation does not scale.  
Systems should be made deterministic as early as possible.

---

### 2. Environment Consistency is Critical

Local success is meaningless unless it can be reproduced in the target runtime environment.

---

### 3. Dependency Conflicts Must Be Diagnosed Early

Classpath and transitive dependency issues can silently break distributed systems.

---

### 4. Problem Isolation Accelerates Debugging

Using known working components helps separate **environment issues from application issues**.

---

### 5. Structured Debugging Saves Engineering Time

Tracking experiments and introducing constraints transforms debugging from chaos into a controlled process.

---

# Summary

If I approached this problem today, I would focus on:

- enforcing **environment consistency**  
- isolating the problem early  
- managing dependencies systematically  
- structuring experimentation  

This would significantly reduce ambiguity and lead to a faster, more reliable resolution.

---

# Behavioral Questions This Story Can Answer

- How would you do something differently today?  
- Tell me about a time you learned from a mistake  
- Tell me about a time you dealt with a difficult technical problem  
- Tell me about a time you improved a process  

---