# The API

### POST https://localhost:3000/files/upsert

This endpoint handles both create and update of TEI file objects within TAPAS collections, which may be either an actual TEI record content or supporting *ography content.  The previous Drupal implementation of the site had a fairly tangled set of hook triggers that made it impossible to tell whether something was being created or updated.  Once we are definitively certain that this won't happen again we can think about turning these /upsert endpoints into the appropriate create and update ones.  

When **creating** an object (that is to say, when the repository can find no object with the ID specified in the 'key' field), all fields besides the support_files field are required.  When updating a record, the only required fields are authentication stuff and the key of the record to be updated.  Changes will from there only be applied to fields that are specified.  

The http fields that this endpoint expects are: 

* **email** : The email address associated with your API token.  This is for authentication and has nothing to do with your record.
* **token** : Your API token.  Since there is one (1) user who should have one of these for quite a while, swing by my cubicle and ask me about getting this.  This is for authentication and has nothing to do with your record.
* **did** : The **D**rupal **id** of this TEI record in the Drupal database.  This cannot be updated after creation.
* **collection_did** : The unique ID of the Collection object in Drupal that this record belongs to.  Update this by passing in a new collection key, which will move the TEI object.
* **mods** : A complete MODS record text blob.  To update this, pass in another complete MODS record, which will fully replace the previous one.
* **file** : The actual TEI record to be ingested.  To update this, pass in a new TEI file that will completely replace the previous one.
* **depositor** : The unique ID of the user who deposited this item in Drupal.  To update this, pass in a new ID which will overwrite the previous one.
* **support_files** : A zip file containing all of the page images associated with this file.  These will be unzipped and stored as auxiliary content objects with the TEI core record.  To update this pass in a new zip file with the desired new set of images, which will overwrite the previous image set.
* **access** : The access rights of the object in Drupal.  May be 'public' or 'private.'  Update this by  passing in a new level.
* **file_type** : The sort of file that this object is.  May be 'tei_content' or 'ography.'  This cannot be updated after creation.

### DELETE https://localhost:3000/files/:did 

This endpoint deletes from the repository the TEI content object/ography with the given did.  This is final and irreversible. 

The http fields that this endpoint expects are: 
* **email** : The authenticating user's email. 
* **token** : The authenticating user's API token. 

### POST https://localhost:3000/collections/upsert

This endpoint handles both creation and update of TAPAS collection level objects.  All TAPAS collection objects are expected to belong to a TAPAS project, stored as a community in the repository.

All fields are required on create of a collection.  No fields (besides auth info and a did, obviously) are required for an update.  Updates will be selectively applied to the fields provided.  Fields behave as specified in the files/upsert documentation unless specified otherwise.

The http fields that this endpoint expects are: 

* **email** : Authenticating user's email. 
* **token** : Authenticating user's API token. 
* **did** : The **D**rupal **id** of this collection in the Drupal database.  
* **project_did** : The Drupal id of this collection's parent project in the Drupal database.
* **depositor** : The unique ID of the user who created this collection in Drupal. 
* **access** : The access level of this object in Drupal.  May be either 'public' or 'private.'
* **title** : The title of this collection. 
* **description** : A description of this collection.

### DELETE https://localhost:3000/collections/:did 

This endpoint deletes from the repository the collection with the given did.  This is final and irreversible. 

The http fields that this endpoint expects are: 
* **email** : The authenticating user's email. 
* **token** : The authenticating user's API token.

### POST https://localhost:3000/communities/upsert

This endpoint handles both creation and update of TAPAS project-level objects.  Unlike files and collections, communities/projects do not specify a parent.  They are automatically assigned to the root TAPAS Project object, which is system generated. 

All fields are required on create of a project.  No fields (besides auth info and a did, obviously) are required for an update.  Updates will be selectively applied to the fields provided.  Fields behave as specified in the files/upsert documentation unless specified otherwise.

The http fields that this endpoint expects are: 

* **email** : Authenticating user's email.
* **token** : Authenticating user's API token. 
* **did** : The **D**rupal **id** of this project in the Drupal database. 
* **members** : An array containing the user id's of all people associated with this project in the Drupal database.  To update this, pass a new array which will completely overwrite the previous membership.
* **depositor** : The unique ID of the user who created this project in Drupal. 
* **access** : The access level of this object in Drupal.  May be 'public' or 'private.' 
* **title** : The title of this project in Drupal. 
* **description** : The description of this project in Drupal. 

### DELETE https://localhost:3000/communities/:did 

This endpoint deletes from the repository the project with the given did.  This is final and irreversible. 

The http fields that this endpoint expects are: 
* **email** : The authenticating user's email. 
* **token** : The authenticating user's API token.