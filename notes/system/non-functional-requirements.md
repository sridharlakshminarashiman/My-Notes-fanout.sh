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



&nbsp;

&nbsp;
