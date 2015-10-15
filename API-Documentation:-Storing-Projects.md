### GET https://base_url/communities:did 

Returns a JSON representation of the requested project, or a 404 if the requested project does not exist.  The format of a successful response is as follows: 

````json 
{ "message" : 
    { "members" : ["member_one", "member_two"], 
      "depositor" : "the_depositor", 
      "access" : "public_or_private", 
      "thumbnail" : "thumbnail_file_name", 
      "title" : "project_title", 
      "description" : "project_description"
    } 
} 
````

### POST https://base_url/communities/:did

This endpoint handles both creation and update of TAPAS project-level objects.  Unlike files and collections, communities/projects do not specify a parent.  They are automatically assigned to the root TAPAS Project object, which is system generated. 

All fields are required on create of a project.  

No fields are required for an update and updates will be selectively applied to the fields provided.  The only field that cannot be updated on a preexisting Community is **depositor**.   

The http fields that this endpoint expects are: 

* **members** : An array containing the user id's of all people associated with this project in the Drupal database.  To update this, pass a new array which will completely overwrite the previous membership.
* **depositor** : The unique ID of the user who created this project in Drupal. 
* **access** : The access level of this object in Drupal.  May be 'public' or 'private.' 
* **thumbnail** : An image file that should be used as the thumbnail when displaying this record.
* **title** : The title of this project in Drupal. 
* **description** : The description of this project in Drupal. 

### DELETE https://base_url/communities/:did 

This endpoint deletes from the repository the project with the given did.  This is final and irreversible.  