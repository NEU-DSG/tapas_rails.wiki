# The API

**NB:** The previous implementation of the Drupal site had hook behavior complex enough to make figuring out whether a given request to the repository ought to hit the update endpoint or the creation update functionally impossible.  This necessitated a migration to these annoyingly named upsert endpoints.  While it's unlikely the rebuild will have as many problems we're sticking with these until we're sure. 

### Authentication Stuff

Let me figure out this for real and then get back to everyone.


### POST https://localhost:3000/collections/:did

This endpoint handles both creation and update of TAPAS collection level objects.  All TAPAS collection objects are expected to belong to a TAPAS project, stored as a community in the repository.

All fields are required on create of a collection.  No fields (besides auth info and a did, obviously) are required for an update.  Updates will be selectively applied to the fields provided.  Fields behave as specified in the files/upsert documentation unless specified otherwise.

The http fields that this endpoint expects are: 
* **project_did** : The Drupal id of this collection's parent project in the Drupal database.  If specified on collection update, this field will be ignored. 
* **depositor** : The unique ID of the user who created this collection in Drupal. 
* **access** : The access level of this object in Drupal.  May be either 'public' or 'private.'
* **title** : The title of this collection. 
* **description** : A description of this collection.

### DELETE https://localhost:3000/collections/:did 

This endpoint deletes from the repository the collection with the given did.  This is final and irreversible. 

### POST https://localhost:3000/communities/:did

This endpoint handles both creation and update of TAPAS project-level objects.  Unlike files and collections, communities/projects do not specify a parent.  They are automatically assigned to the root TAPAS Project object, which is system generated. 

All fields are required on create of a project.  No fields (besides auth info and a did, obviously) are required for an update.  Updates will be selectively applied to the fields provided.  Fields behave as specified in the files/upsert documentation unless specified otherwise.

The http fields that this endpoint expects are: 
 
* **did** : The **D**rupal **id** of this project in the Drupal database. 
* **members** : An array containing the user id's of all people associated with this project in the Drupal database.  To update this, pass a new array which will completely overwrite the previous membership.
* **depositor** : The unique ID of the user who created this project in Drupal. 
* **access** : The access level of this object in Drupal.  May be 'public' or 'private.' 
* **title** : The title of this project in Drupal. 
* **description** : The description of this project in Drupal. 

### DELETE https://localhost:3000/communities/:did 

This endpoint deletes from the repository the project with the given did.  This is final and irreversible.  