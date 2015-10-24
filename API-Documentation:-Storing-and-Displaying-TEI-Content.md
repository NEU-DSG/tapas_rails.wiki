### Standard error response 
When any of these endpoints return a 400, they also return a JSON response listing the errors encountered like so: 
````json
{ "errors" : ["error1", "error2", "error3"] } 
````

### GET https://base_url/files/:did/tei

This endpoint serves back the original, unmodified TEI document that a user uploaded as a raw XML document.  

### GET https://base_url/files/:did/teibp 

This endpoint serves back the TEI Boilerplate [(more about it here)](http://dcl.ils.indiana.edu/teibp/) rendition of this TEI record.  

### GET https://base_url/files/:did/tapas_generic 

This endpoint serves back the TAPAS Generic rendition of this TEI record.

### GET https://base_url/files/:did/mods

Returns html representing the mods metadata for this TEI record, wrapped up inside a data list.

### GET https://base_url/files/:did 

Returns either the status of the record with the specified Drupal ID or a 404 error if no record with that Drupal ID can be found.  Note that invalid API requests sent on record create will cancel the ingest process before any record is created, leading to a Drupal ID that permanently 404s. 

The three possible states for records that are successfully created are 'COMPLETE', 'INPROGRESS', and 'FAILED.'  Records marked complete have been successfully ingested into the repository, and should be available for usage.  Records marked in-progress are currently processing, and access to the object by end users should be limited until the object has been marked complete.  Records marked failed have entered an invalid state that cannot be recovered from without the user resubmitting or, more commonly, manual intervention.  

Records in each different display state return different data about the object, expressed as a JSON object. 

For records that are complete, the following info will be returned: 
````json
{ "status" : "COMPLETE", 
  "since" : "ISO8601 UTC time when record was completed", 
  "collection_dids" : ["did1", "did2"], 
  "tei" : "Filename of the TEI or a blank string if no TEI File exists (indicates that in truth the record failed", 
  "support_files" : ["page_image_one_filename", "page_image_two_filename"], 
  "depositor" : "depositor_uuid", 
  "access" : "public_or_private"
}
````

For records that have failed to upload, the following information is returned: 
````json
{ "status" : "FAILED", 
  "since" : "ISO8601 UTC time when record upload failed", 
  "errors_display" : ["list_of_user_friendly_errors, suitable for display on the frontend"], 
  "errors_system" : ["error messages that should be logged by the system but not displayed"], 
  "stacktrace" : "A stacktrace for errors that caused upload failure -> never display this to users", 
}
````

For records that are in progress, the following information is returned: 
````json
{ "status" : "INPROGRESS", 
  "since" : "ISO8601 UTC time when record update started", 
}
````

Note that this does not currently display any information about the various display_x fields passed in during record creation/update.  Note also that the drupal access of a given record is computed by examining the access levels of all of its collections.

### POST https://base_url/files/:did/

This endpoint handles creation of TEI file records within the repository.  Both support files (*ographies, odd_files, etc) and primary content documents should be uploaded through this endpoint.  

On CREATE of a new TEI document, the following fields are required: **collection_dids**, **tei**, **depositor**, and **file_types**. 

On UPDATE no fields are required and the following fields are forbidden: **depositor**. 

The http fields that this endpoint expects are: 
* **collection_dids** : An array of Drupal IDs that this CoreFile should be associated with.  To update this, pass in a new array that will entirely replace the previous collection relationships.   
* **tei** : The literal TEI file associated with this record.  Reading interface versions of this file will be generated.
* **display_title** : A sanitized version of this TEI file's title. 
* **display_authors** : An array listing sanitized author names. 
* **display_contributors** : An array listing sanitized contributor names.  
* **display_date** : A date.  For any TEI record there are several dates associated with it that may be considered significant, but for our 1.0 launch we're just asking for a single date that will be used everywhere.  Must be in ISO-8601 format. 
* **support_files** : A .zip file containing all of the files associated with this TEI record.  When support file updates are required, _every_ support file still attached to this TEI record must be sent in this zip; preexisting support type files are purged before adding new ones.  Currently the __only__ supported files are page images that are embedded in the TEI document and the thumbnail associated with this record.  The expected zip file structure is this: 
````
+--|page_images
+----|page_image_one.png
+----|page_image_two.jpg
+----|etc (Arbitrarily many supported)
+--|thumbnail
+----|thumbnail.jpg (Only one)
````
* **depositor** : The unique ID of the user who deposited this item in Drupal.  This cannot be updated after create.
* **file_types** : The sort of file that this object is.  May be any arbitrary subset of the following:
    * 'personography'
    * 'bibliography' 
    * 'placeography' 
    * 'orgography' 
    * 'odd_file' 
    * 'otherography'

### DELETE https://base_url/files/:did 

This endpoint deletes the TEI record/ with the given did.  This is final and irreversible. 