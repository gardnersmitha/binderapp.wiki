### User Definitions

* **Buyer** - an unauthenticated user on the receiving end of a request
* **Agent** - an authenticated user with permissions to send a request
* **Office Manager** - an authenticated user with permissions to see all requests with a specific destination account
* **Admin** - a super-user who has backend access (does not need a full UI to take actions)

### Feature List

* An admin can create a new agent account
* An admin can create a new destination account
* An agent can log in and log out of the application
* An agent can create a new request
* An agent can share a request link via email and SMS/iMessage
* An agent can view a list of all created requests
* An agent can see the status of all created requests (sent, pending, complete)
* An agent can receive an SMS/email notification when request status changes (e.g. request complete)
* A buyer can open a request link in a browser on desktop and mobile
* A buyer can successfully authenticate a bank account using Plaid's auth UI
* A buyer can successfully authorize an ACH transfer to a destination account
* **A buyer can successfully transfer money using ACH from a bank account to a destination account**
* A buyer can receive an email confirmation of a successful transfer to a destination account
* An office manager can view a list of requests tied to destinations accounts under their permission
* An office manager can view the status, requesting agent user, and property information for requests requests tied to destinations accounts under their permission

### Backlog
* An agent/office manager can refund a transaction
* An agent can invalidate/delete a request link
* An agent can send a referral link to other agents
