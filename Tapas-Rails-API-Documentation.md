# The API

### POST https://localhost:3000/files/upsert

Post to this location to tell tapas_rails to ingest into Fedora, solrize, and send to eXist-db any piece of valid TEI data.

```json
{
  "email" : "The email address associated with your API token",
  "token" : "Your API token.  Since there is one (1) user who should have one of these for quite a while, swing by my cubicle and ask me about getting this",
  "mods" : "A complete MODS record text blob", 
  "file" : "The actual TEI record to be ingested", 
  "depositor" : "The unique ID of the user who deposited this item in Drupal", 
  "key" : "The unique ID of this TEI record in the Drupal database", 
  "collection_key" : "The unique ID of the Collection object in Drupal that this record belongs to", 
  "support_files" : "A zip file containing all of the page images associated with this file.  These will be unzipped and stored as auxiliary content objects with the TEI core record",
   "access" : "The access rights of the object in Drupal.  May be 'public' or 'private.'" 
}
```

### POST https://localhost:3000/collections

TODO

### POST https://localhost:3000/communities

TODO