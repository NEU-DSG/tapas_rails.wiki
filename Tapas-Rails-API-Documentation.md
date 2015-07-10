# The API

**NB:** The previous implementation of the Drupal site had hook behavior complex enough to make figuring out whether a given request to the repository ought to hit the update endpoint or the creation update functionally impossible.  This necessitated a migration to these annoyingly named upsert endpoints.  While it's unlikely the rebuild will have as many problems we're sticking with these until we're sure. 

### Authentication Stuff

Let me figure out this for real and then get back to everyone.

### GET https://localhost:3000/files/:did/tei

This endpoint serves back the original, unmodified TEI document that a user uploaded.  

### GET https://localhost:3000/files/:did/teibp 

This endpoint serves back the TEI Boilerplate [(more about it here)](http://dcl.ils.indiana.edu/teibp/) rendition of the TEI record @ :did. 

### GET https://localhost:3000/files/:did/tapas_generic 

This endpoint serves back the TAPAS Generic rendition of the TEI record @ :did.  

### POST https://localhost:3000/files/:did/

This endpoint handles creation and update of TEI File objects, which can currently be project level support content (*ographies and .odd files) or TEI content documents associated with various collections.  

#### When creating a project level TEI support file: 
You must specify the correct **file_type** and a **project_did**.  The **collection_dids** param is ignored when a **file_type** other than "tei_content" is specified.  

Required fields are **tei**, **depositor**, **file_type**, and **project_did**.  

This returns a 202 status code on success and a 400 if the request is invalid with the following format: 
````json
{ "errors": ["error_1", "error_2", "error_3"] }  
````

#### When creating a collection level TEI content file: 
You must specify **file_type** as "tei_content" and specify the **collection_dids** param.  The **project_did** param will be ignored for requests where **file_type** equals "tei_content." 

Required fields are **tei**, **depositor**, **file_type**, and **collection_dids** 

On success, this returns a 202 and a MODS metadata record like so:
```json 
{ "mods" : "<mods>Record...</mods>" }
````

On failure, this returns a 400 and an array of errors as specified above. 

#### When updating a project level TEI support file: 
No params are required.  You may not update the **file_type**, **project_did**, or **depositor**.  Only a new **tei** param can be passed.

This returns a 202 on success and a new MODS metadata record like so: 
````json 
{ "mods" : "<mods>Record</mods?" } 
````

#### When updating a collection level TEI content file: 
No params are required.  You may only pass updated **tei** or an updated .zip of **support_files**. 

The http fields that this endpoint expects are: 
* **collection_dids** : An array of Drupal IDs that this CoreFile should be associated with.  To update this, pass in a new array that will entirely replace the previous collection relationships.  
* **tei** : The literal TEI file associated with this record.  Derivatives will be generated for this file.
* **support_files** : A .zip file containing all of the files associated with this TEI record.  When support file updates are required, _every_ support file still attached to this TEI record must be sent in this zip; preexisting support type files are purged before adding new ones.  Currently the __only__ supported files are page images. 
* **depositor** : The unique ID of the user who deposited this item in Drupal.  To update this, pass in a new ID which will overwrite the previous one.
* **file_type** : The sort of file that this object is.  May be 'tei_content' or 'ography.'  This cannot be updated after creation.

### DELETE https://localhost:3000/files/:did 

This endpoint deletes the TEI record/ography with the given did.  This is final and irreversible. 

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