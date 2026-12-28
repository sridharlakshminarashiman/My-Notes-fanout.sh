# Non-functional requirements

<sub>System Design In Depth · <a href="https://fanout.sh/system/archive/non-functional-requirements">Open the lesson</a></sub>

In our brief so far, we have written, what the system does but not **'how well it does it?'**

example - some one says it is fast and others says it is slow -&gt; what **fast** means.

- it should be **fast:** 
  - Averages vs percentiles (with right answers) as wrong answers can speed up the process and will defy the purpose of the service and make the status invisible. Which clock? How busy is it? --&gt; **with 10,000 (how busy) opens a second at least 95 in 100 (how many) get the right answer (the right answer) within 1 second (how long) measured at our server (which clock).**
  - Another example - On a Friday evening, 5 bookings in the same minute, at least 95 in 100, get the right answer within 2 seconds, measured at our server.
- it should **work all day:** 
  - should it work 100 percent of the time? - Every step closer to it, costs more. ---&gt; We can't measure in terms of time, because 99.9% time success in terms of time would mean 0.1% in day and night similar; but in days we'll have larger traffic and we would lose more customers. Hence we go for 'opens' (not time based metric): **it should work all day, in every 30 days, at least 999 in 1000 to get the right answer.**
- it should **never lose a link:**
  - if our server is down, the link that doesn't open now will open later, but if the link is lost, it can't remember what is stored.
  - Recovery Point Objective (RPO): how much you may lose. Example - 10 min of new links gone.
  - Recovery Time Objective (RTO): how long it may take. Example - 30 mins when nothing worked.
  - When **one disk** breaks, **no link** is lost, back within **5 minutes.**

Now we have three sentences, how do we **check** them?

1. fast: send 10,000 gets a second to the test copy of the service, and count the good ones.
2. never lose a link: for a lost disk, break a test copy on purpose, brings the links back and count them
3. all day: is different; no test today can tell you what would happen in the next 30 days. So we keep counting.

**<u>Interview Notes:</u>** 

**Q01easy**

### **What are SLIs, SLOs and SLAs, and why are they important?**

An SLI is the measured quantity (for example the fraction of eligible requests that return a correct answer within the deadline), an SLO is the target for it over a stated window, and an SLA is the external agreement with consequences if it is missed.

A strong answer defines the eligible requests and the measurement boundary, counts failed or timed-out attempts as misses, and notes that a time-based and a request-based percentage are not interchangeable.

Sources

**[jointaro.com](https://www.jointaro.com/interviews/companies/ibm/experiences/sre-engineer-india-october-14-2024-accepted-offer-positive-9dab99a9/ "Sre engineer india october 14 2024 accepted offer positive 9dab99a9")[Google SRE](https://sre.google/sre-book/service-level-objectives/ "Service level objectives")[Fanout](https://fanout.sh/system/archive/non-functional-requirements "Non functional requirements")**

**Q02medium**

### **Explain RPO and RTO. How do you decide what they should be?**

RPO bounds how much acknowledged data may be lost, expressed as time; RTO bounds how long restoring service may take. They are set per failure scenario (process restart, lost disk, lost region) with the product owner, because each tighter target needs a different mechanism and cost: more frequent copies for RPO, ready replacement capacity for RTO.

A strong answer says when the clock starts and how the target is verified (a restore drill), since neither number is real until it has been measured.

Sources

**[opsresolve.com](https://www.opsresolve.com/interview/disaster-recovery/explain-rpo-and-rto-how-do-you-decide-what-they-should-be "Explain rpo and rto how do you decide what they should be")[PostgreSQL](https://www.postgresql.org/docs/16/backup.html "Backup")[Fanout](https://fanout.sh/system/archive/non-functional-requirements "Non functional requirements")**

**Q03easy**Practice question · L1

### **What is an error budget, and how many minutes of downtime does a 99.9% monthly availability SLO allow?**

An SLI is the measured number (for example, the fraction of requests that succeed within 2 seconds). An SLO is the target for it. The error budget is whatever the SLO leaves over: 100% minus the target.

text

Copy

```
budget = (1 - 0.999) x 30 days x 24 h x 60 min = 0.001 x 43,200 min = 43.2 min per month
```

The budget is a spending account. While it is healthy you ship fast; once it is burnt you freeze risky launches and fix reliability. For ML services, define "bad" carefully. A request that returns HTTP 200 but takes 30 seconds, or a response cut off by a timeout, should count against the SLI. Otherwise the dashboard stays green while users suffer.

**Follow-up:** The same 99.9% is measured over requests instead of time; what changes? Say that traffic-weighted counting means a bad hour at 3 a.m. costs far less budget than a bad hour at peak.



&nbsp;

&nbsp;
