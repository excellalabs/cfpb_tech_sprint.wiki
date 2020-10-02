### Goal
Key into inaccuracies in adverse actions. Ensure accuracy.
  
### Issues
* How identities can be stolen  
** Someone makes a submission, says they were denied credit line; says it was based on bad data in their credit report.  
** They put their address on top of another in a bill.  
* What is an adverse action, business process?  
** If you said you applied for a credit card and were denied, and they used inaccurate info, you could submit a complaint, and they could review what you submitted and provide that data to the company as a service.  
  
### Benefits of this project? 
* We will be able to showcase our tools/abilities;  
* be able to have CFPB show off our items when they show off new stuff. Include this in use cases for Excella and CFPB - that they are after quality.  
  
### Solution
We've done NLP to access docs and identify other source docs - alert similarities. Allow users to see the similar documents  
Recognize similarities in docs. We can leverage knowledge from other groups who have worked on this. They were looking for paraphrasing, synonyms, etc. In this case, they would have taken an existing bill except for changing the address and printing it out.
  
### Scope
* Use only text  
* Create sample data for training  
* Check kilowatt hours, they shouldn't be the same  
* Future: Check other sources of address to verify  
  
### Not in Scope  
* Will not use OCR solution  
  
### Other notes  
* CFPB has a database of complaints, and only keep it visible for a short time.  
* CFPB can script putting a report through.  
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



