# Requirements clarification

<sub>System Design In Depth · <a href="https://fanout.sh/system/archive/requirements-clarification">Open the lesson</a></sub>

- Before we draw, we ask. This step is called Requirements Classification. We'll convert a short sentence into a 'brief'.
- Start with - 1) People - Ask for end-to-end journey and map the different parties interacting with the system - map the roles - Customer, Contributor, Stakeholder
- Look for questions like - Who can create a ticket? Who can open the link (whether it is no sing-in)? Who can switch off the service? Is the result permament?
- Also write, what is not included deliberately.
- **All these are our 'Guesses'. It only becomes a requirement, if the person who owns the products says 'Yes'.** SO CLEARLY READ OUT THE ASSUMPTIONS, GUESSES, CONTRAINTS, ADN MENTAL MODEL WITH THE USER.
- Then ask, 'What must never go wrong?' This will help us to get the invariants (always true the whole time) - Example - for a URL shortener, it would be - one code, one link, the link keeps working for at least 5 years.
- size and speed - for later lesson
- How do we decide whether a brief is good enough? Here is the test - Break one part and see if the brief says what should happen
- The brief had the following - 

1. One sentence given
2. **Who** are going to use the system? 
3. What must always stay true? --&gt; **Invariants** (Ask what must remain true.) --&gt; Also identify the authoritative data.
4. How old the refresh / cache should be? --&gt; **Freshness** needs its own question (for caching).
5. Now and Later: **Separate work that must finish now from work that can wait**
6. How much? **Put numbers and boundaries in the brief**

   Keep these questions nearby when the conversation moves beyond the ordinary request:
   
   | **Area**    | **Question to settle**                                                       |
   | :----------- | :---------------------------------------------------------------------------- |
   | Scale       | How many reads and writes arrive, how bursty are they, and in which regions? |
   | Retention   | How long must records remain, and what growth should we plan for?            |
   | Reliability | Which operations may degrade, and how quickly must service and data recover? |
   | Privacy     | Who can read each record, and which sensitive fields are actually needed?    |
   | Scope       | Which workflows are required now, and which are explicitly deferred?         |
   

   <br>
7. Break and see if the brief had the answers
