# Availability, durability, consistency, cost

<sub>System Design In Depth · <a href="https://fanout.sh/system/archive/availability-durability-consistency-cost">Open the lesson</a></sub>

In the link shortener example -

before printing the link on the posters, Maya opens the link via my phone. The link says -&gt; Unknown code, while my web browser while setting up said - the link is ready. What happened? 

Us (engineers): Maya gave us the long link, we gave the short link and saved the link in two places (Main DB + Click DB).

**What makes a link reliable?**

Test 1: Can I open the link now?

Let's say the database broke, so the link click won't lead you to the website you desire for. But after sometime it would. But what if the chart broke, we can still get the desired website.

**Availability:** means, you can do what you came to do , when you need to.

Test 2: What survives the failure? 

So Maya uses our App to create the link. The link and shortened link stays in the mobile app memory but before it saves it to the database, the app crashes. but if we design the system so that the shortened link is only given to Maya when the data gets stored in the database and the database commits the change. 

**Durability:** Will a confirmed save survive the failure we care about ?

Test 3: What may the next read observe? **Test 3: What may the next read observe?**

Now creation succeeds, but the creator immediately follows the short link through a replica that has not received the new mapping. It returns “unknown code.” The data may be durable on the writer, yet the read violates the user's expectation.

**Consistency** describes the rules relating reads and writes, including their visibility and ordering. For this path, the concrete requirement is that a read started after successful creation can find the valid mapping. An immutable destination does not remove this first-read problem.
