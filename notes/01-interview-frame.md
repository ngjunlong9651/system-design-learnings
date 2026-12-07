# 01 · The interview frame

The system design interview is an open-ended conversation that you lead. Four steps keep it structured.

| Step | Time (of ~45 min) | What to do |
|---|---|---|
| 1. Use cases, constraints, assumptions | 5 to 8 min | Ask the questions below. Write answers and assumptions on the board. |
| 2. High-level design | 8 to 10 min | Sketch the main components and connections. Justify each in one sentence. |
| 3. Core components | ~15 min | Go deep on what matters: API, data model, the hard algorithm. |
| 4. Scale the design | 10 to 15 min | Find bottlenecks from your numbers. Load balancer, horizontal scaling, caching, sharding, queues. Name trade-offs. |

Timings are my suggested split, not from the primer.

## Step 1 questions
**Scope**
- Who is going to use it, and how?
- What does the system do? What are the inputs and outputs?

**Scale**
- How many users? How much data?
- How many requests per second?
- What is the read to write ratio?

**FDE additions (mine)**
- What outcome does the customer want, and how will we measure success?
- What data can we access, and where must it stay?
- Which regulations or security reviews apply?

## Habits
- Say the customer's outcome and a number early, then tie design choices back to it.
- If the interviewer won't give numbers, propose them and say you'll revisit.
- Close with cost, security, monitoring and how you would hand the system over.
