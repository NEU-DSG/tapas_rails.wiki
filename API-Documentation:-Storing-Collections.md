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