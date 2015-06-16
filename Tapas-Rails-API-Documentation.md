# The API

**NB:** The previous implementation of the Drupal site had hook behavior complex enough to make figuring out whether a given request to the repository ought to hit the update endpoint or the creation update functionally impossible.  This necessitated a migration to these annoyingly named upsert endpoints.  While it is unlikely that the rebuild will be as tangled, in the name of caution I'm sticking with the upsert thing until it's proven needless.

### POST https://localhost:3000/files/upsert

This endpoint handles creation and update of TEI file objects.  These may be either TEI files or supporting *ography content. 

When posting with a did that does not yet exist in the repository, all fields besides support_files are required.  When updating a record, only auth info and a did are required.  Changes on update will only be applied to fields that are specified.  

The http fields that this endpoint expects are: 

* **email** : The email address associated with your API token.  This is for authentication and has nothing to do with your record.
* **token** : Your API token.  Since there is one user who should have one of these for quite a while, swing by my cubicle and ask me about getting this.  This is for authentication and has nothing to do with your record.
* **did** : The **D**rupal **id** of this TEI record in the Drupal database.  This cannot be updated after creation.
* **collection_did** : The unique ID of the Collection object in Drupal that this record belongs to.  Update this by passing in a new collection key, which will move the TEI object.
* **files** : A .zip file containing all of the files associated with this TEI record.  This file is expected to have the following directory structure: 
```
.
|-- mods.xml (The MODS metadata for this record - must be named 'mods.xml') 
|-- tfc.xml (The Tapas Friendly Copy version of this TEI record - must be named 'tfc.xml') 
|-- tei 
    |-- tei.xml (The literal TEI file for this record.  Can have any filename) 
|-- teibp 
    |-- teibp.html (The TEI Boilerplate rendition of this TEI record.  Can have any filename)
|-- tapas_generic 
    |-- tapas_generic.html (The TAPAS generic rendition of this TEI record.  Can have any filename)
|-- support_files 
    |-- support_file_one.jpg (PNG or JPEG page images associated with this core record) 
    |-- support_file_two.png
    |-- and etc. 
```
* **depositor** : The unique ID of the user who deposited this item in Drupal.  To update this, pass in a new ID which will overwrite the previous one.
* **access** : The access rights of the object in Drupal.  May be 'public' or 'private.'  Update this by  passing in a new level.
* **file_type** : The sort of file that this object is.  May be 'tei_content' or 'ography.'  This cannot be updated after creation.

### DELETE https://localhost:3000/files/:did 

This endpoint deletes the TEI record/ography with the given did.  This is final and irreversible. 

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