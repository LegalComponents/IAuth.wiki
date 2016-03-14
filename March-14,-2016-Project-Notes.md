# Project Checkin Agenda.  
**March 14, 2016**

> Question: Should we implements IPFS https://github.com/LegalComponents/IAuth/issues/11   Factors to consider - once a file is on IPFS it cannot be deleted, IPNS cannot be used for our user case at the moment.

* Comment: If IPFS isn't a good fit for this, how about we implement it with UnWorkshop to keep track of the final CSV files with each round of proposals/ratings?

> Question: Determine the additional scopes that we need to implement - https://github.com/LegalComponents/IAuth/issues/7

* Comment: I think the best scope in both Google and GitHub is file management (create/modify/delete files in Drive and/or a Repo, accordingly).  Specifically, I think the file permission should be used initially to deliver a copy of the user's profile in JSON. This will create enough variety of common scenarios to base a good set of contract clauses upon.  

* Also, later today (after a little nap time) I'll be visiting with people at MIT CSAIL who run our OpenID Connect service to learn exactly how to register protected resources on our servers and issue new scopes for apps to access that resources.  I think this will allow us to customize some perfect example OAuth 2 scopes and IAuth contract terms to make a very compelling demo.  If possible, I'll also set up the MIT custom scope to enable the same "create/modify/delete" file management permission on some directory or other of the account holder.  

> Question: Some ideas on https://github.com/LegalComponents/IAuth/issues/6 can help me in the implementation

* Comment: What sorts of ideas are you asking about or looking for?