### GET https://base_url/collections/:did 
Returns a JSON representation of the requested collection, or a 404 if the requested project does not exist. The format of a successful response is as follows:

````json
{ "message" : 
    { "project_did" : "drupal_id_of_parent_project", 
      "depositor" : "depositor_uid", 
      "thumbnail" : "thumbnail_filename", 
      "access" : "public_or_private", 
      "title" : "collection_title", 
      "description" : "collection_description" 
    } 
}
````

### POST https://base_url/collections/:did

This endpoint handles both creation and update of TAPAS collection level objects.  All TAPAS collection objects are expected to belong to a TAPAS project, stored as a community in the repository.

All fields are required on create of a collection.  The only fields that may be changed during an update are **access**, **title**, and **description**.  Fields provided beyond these will be ignored.

The http fields that this endpoint expects are: 
* **project_did** : The Drupal id of this collection's parent project in the Drupal database.
* **depositor** : The unique ID of the user who created this collection in Drupal. 
* **thumbnail** : An image file that should be used as the thumbnail when displaying this record.
* **access** : The access level of this object in Drupal.  May be either 'public' or 'private.'
* **title** : The title of this collection. 
* **description** : A description of this collection.

### DELETE https://base_url/collections/:did 

This endpoint deletes from the repository the collection with the given did.  This is final and irreversible. 