### Goal
Key into inaccuracies in adverse actions. Ensure accuracy.

### Issues
* Steal identity: make submission, say they were denied credit line; say it was based on their bad data in their credit report. (they just put their address on top of another in a bill. We've done NLP to access docs and identify other source docs - alert similarities. Allow users to see the similar documents
* Create sample data for training
* What is an adverse action, business process: If you said you applied for cc and were denied, and that they used inaccurate info, you could submit a complaint, and they could review what you submitted and provide that data to the company as a service. Fictitious claims are bad.
* What do we wan to get out of it? We will be able to showcase our tools/abilities; be able to have CFPB show off our items when they show off new stuff. Include this in use cases for Excella and CFPB - that they are after quality.
* Groupings: CFPD has a database of complaints, and only keep it visible for a short time. 
* They can script putting a report through.

### Solution
Recognize similarities in docs. We can leverage knowledge from other groups who have worked on this. They were looking for paraphrasing, synonyms, etc. In this case, they would have taken an existing bill except for changing the address and printing it out.

### Scope
* Use only text
* Generate sample data
* Check kilowatt hours, they shouldn't be the same
* Future: Check other sources of address to verify

### Not in Scope
* Will not use OCR solution

### Other notes
* KEYWORD: Use "inaccurate information" not "fraud"

### Timeline 
* Sprint is October 5-9
* Before then, create manufactured data
* Spin up environment
* Develop algorithms
* Run iterations on the process
* Talk about how we might scale this

### Next Steps
* Daily standup (10:00 am)
* Planning sessions (9/21,22)



