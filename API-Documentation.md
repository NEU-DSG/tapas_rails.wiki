# The API

**NB:** The previous implementation of the Drupal site had hook behavior complex enough to make figuring out whether a given request to the repository ought to hit the update endpoint or the creation update functionally impossible.  This necessitated a migration to these annoyingly named upsert endpoints.  While it's unlikely the rebuild will have as many problems we're sticking with these until we're sure. 

### Documentation

1. [Storing and Displaying TEI Content](https://github.com/NEU-DSG/tapas_rails/wiki/API-Documentation:-Storing-and-Displaying-TEI-Content)
2. [Storing Collections](https://github.com/NEU-DSG/tapas_rails/wiki/API-Documentation:-Storing-Collections)
3. [Storing Projects](https://github.com/NEU-DSG/tapas_rails/wiki/API-Documentation:-Storing-Projects)