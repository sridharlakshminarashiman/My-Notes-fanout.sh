# Logical system design

<sub>System Design In Depth · <a href="https://fanout.sh/system/archive/logical-system-design">Open the lesson</a></sub>

- Once a copy of your code is created (ex- your web page code is copied to mobile application code). When a code piece is updated (scam check), we forget to update the copied code for the mobile application. --&gt; **We need to create a code so that there is no second copy. Finding this arrangement is called 'Logical System Design': which part of the code does which work (but not which machine? - that's for later).** 
- **Three questions get you to Logical System Design:**

1. What happens, **step by step**?
2. What would **make a step change**? - Put together what **changes together**. (What would happen if there is a new page design, or if we want to have longer links, or we want refuse more scam links? or we want to store the data in a different database, **which steps are affected?**). Based on these questions, we can create BOX - **page** related: read the address, show the new link; **logic** related: is it a scam?  pick a code?; **storage** related: save code + address. Now each of the boxes can be stored stored as a function: create\_page(), create\_link(), and save(). [2:33](#t=153)
3. for every arrow: What can **come back**? (For the link shortener example, what can come back when a page asks for a link, the logic could give the address back, or say 'no such link' - when someone typed it wrong, or say 'switched off' when the link is a scam, 'we do no know' - the database is not answering.). So for every arrow between two boxes, write down what can come back and ALWAYS WRITE WHAT IF WE DO NOT KNOW? **test it: change one decision.**
