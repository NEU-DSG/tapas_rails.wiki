# The API

### POST https://localhost:3000/files/upsert

This endpoint handles both create and update of TEI file objects within TAPAS collections, which may be either an actual TEI record content or supporting *ography content.  The previous Drupal implementation of the site had a fairly tangled set of hook triggers that made it impossible to tell whether something was being created or updated.  Once we are definitively certain that this won't happen again we can think about turning these /upsert endpoints into proper create and update ones.  

When **creating** an object (that is to say, when the repository can find no object with the ID specified in the 'key' field), all fields besides the support_files field are required.  When updating a record, the only required fields are authentication stuff and the key of the record to be updated.  Changes will from there only be applied to fields that are specified.  

```json
{
  "email" : "The email address associated with your API token.  This is for authentication 
  and has nothing to do with your record",

  "token" : "Your API token.  Since there is one (1) user who should have one of these for quite a
  while, swing by my cubicle and ask me about getting this.  This is for authentication and has 
  nothing to do with your record",

  "mods" : "A complete MODS record text blob.  To update this, pass in another complete MODS 
  record, which will fully replace the previous one.", 

  "file" : "The actual TEI record to be ingested.  To update this, pass in a new TEI file 
  that will completely replace the previous one.", 

  "depositor" : "The unique ID of the user who deposited this item in Drupal.  
  To update this, pass in a new ID which will overwrite the previous one.", 

  "key" : "The unique ID of this TEI record in the Drupal database.  This cannot be updated after creation.", 

  "collection_key" : "The unique ID of the Collection object in Drupal that this record belongs to.
  Update this by passing in a new collection key, which will move the TEI object.", 

  "support_files" : "A zip file containing all of the page images associated with this file.  These will
  be unzipped and stored as auxiliary content objects with the TEI core record.  To update this pass in
  a new zip file with the desired new set of images, which will overwrite the previous image set.",

  "access" : "The access rights of the object in Drupal.  May be 'public' or 'private.'  
  Update this by  passing in a new level.",

  "file_type" : "The sort of file that this object is.  May be 'tei_content' or 'ography.'  
  This cannot be updated after creation."
}
```

### POST https://localhost:3000/collections

TODO

### POST https://localhost:3000/communities

TODO