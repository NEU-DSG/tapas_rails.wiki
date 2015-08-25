# The API

**NB:** The previous implementation of the Drupal site had hook behavior complex enough to make figuring out whether a given request to the repository ought to hit the update endpoint or the creation update functionally impossible.  This necessitated a migration to these annoyingly named upsert endpoints.  While it's unlikely the rebuild will have as many problems we're sticking with these until we're sure.

----

### Rails API Base URLs 

Listed below are the base URLs that you will need to hit to access the rails API.  Note that if you are attempting to access the local development URLs from outside of the Virtual Machine, you will need to edit your /etc/hosts as shown in [these instructions on the Plattr documentation](https://github.com/NEU-DSG-archive/tapas/wiki/Running-tapas,-tapas-rails,-and-eXist-in-the-development-environment#making-rails_apilocalhost-and-drupallocalhost-accessible-on-your-desktop).  

Note also for the local environment that requests **from the host machine to the VM** may require a port other than 8080 if Vagrant autocorrected a collision when bringing up your box.  Requests from **inside the VM to the Rails API** should always be directed to port 8080, as this is the only port on which the VirtualHost is listening.  

* local development (plattr): rails_api.localhost:8080
* staging: rails_api.tapasdev.neu.edu 

### Authorization

All requests to the API require that a token be passed in the Authorization header. 

### Documentation

1. [Storing and Displaying TEI Content](https://github.com/NEU-DSG/tapas_rails/wiki/API-Documentation:-Storing-and-Displaying-TEI-Content)
2. [Storing Collections](https://github.com/NEU-DSG/tapas_rails/wiki/API-Documentation:-Storing-Collections)
3. [Storing Projects](https://github.com/NEU-DSG/tapas_rails/wiki/API-Documentation:-Storing-Projects)