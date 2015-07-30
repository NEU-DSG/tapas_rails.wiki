### Standard error response 
When any of these endpoints return a 400, they also return a JSON response listing the errors encountered like so: 
````json
{ "errors" : ["error1", "error2", "error3"] } 
````

### GET https://localhost:3000/files/:did/tei

This endpoint serves back the original, unmodified TEI document that a user uploaded as a raw XML document.  

### GET https://localhost:3000/files/:did/teibp 

This endpoint serves back the TEI Boilerplate [(more about it here)](http://dcl.ils.indiana.edu/teibp/) rendition of this TEI record.  

### GET https://localhost:3000/files/:did/tapas_generic 

This endpoint serves back the TAPAS Generic rendition of this TEI record.

### POST https://localhost:3000/files/:did/

This endpoint handles creation and update of TEI File objects, which can currently be project level support content (*ographies and .odd files) or TEI content documents associated with various collections.

#### When creating a project level TEI support file: 
You must specify the correct **file_type** and a **project_did**.  The **collection_dids** param is ignored when a **file_type** other than "tei_content" is specified.  

Required fields are **tei**, **depositor**, **file_type**, and **project_did**.  

#### When creating a collection(s) level TEI content file: 
You must specify **file_type** as "tei_content" and specify the **collection_dids** param.  The **project_did** param will be ignored for requests where **file_type** equals "tei_content." 

Required fields are **tei**, **depositor**, **file_type**, and **collection_dids** 

On success, this returns a 202 and a MODS record as xml in the body of the response.

#### When updating a project level TEI support file: 
No params are required.  You may not update the **file_type**, **project_did**, or **depositor**.  Only a new **tei** param can be passed.

This has the same return parameters as support file creation.  

#### When updating a collection(s) level TEI content file: 
No params are required.  You may pass an updated **tei** file, an updated zip of **support_files**, or a new list of **collection_dids**.  

The http fields that this endpoint expects are: 
* **collection_dids** : An array of Drupal IDs that this CoreFile should be associated with.  To update this, pass in a new array that will entirely replace the previous collection relationships. 
* **project_did** : The Drupal ID of the project that this support file belongs to.  Note that passing the collection_dids param and the project_did param at the same time is never valid, and one will be ignored on the basis of the declared file_type.  This cannot be updated after set.  
* **tei** : The literal TEI file associated with this record.  Derivatives will be generated for this file.
* **support_files** : A .zip file containing all of the files associated with this TEI record.  When support file updates are required, _every_ support file still attached to this TEI record must be sent in this zip; preexisting support type files are purged before adding new ones.  Currently the __only__ supported files are page images that are embedded in the TEI document and the thumbnail associated with this record.  The expected zip file structure is this: 
````
+--
+--|page_images
+----|page_image_one.png
+----|page_image_two.jpg
+----|etc (Arbitrarily many supported)
+--|thumbnail
+----|thumbnail.jpg (Only one)
````
* **depositor** : The unique ID of the user who deposited this item in Drupal.  To update this, pass in a new ID which will overwrite the previous one.
* **file_type** : The sort of file that this object is.  May be one of: 
    * 'tei_content'
    * 'ography' 
    * More content types may be added later. 

### DELETE https://localhost:3000/files/:did 

This endpoint deletes the TEI record/ography with the given did.  This is final and irreversible. 

### POST https://localhost:3000/files/:did/metadata 

This endpoint handles user-finalized metadata submitted during step 2 of TEI File upload.  It requires that a CoreFile exist at :did before it is invoked.  Note that metadata submitted this way completely overrides any existing metadata that may be stored in eXist/Hydra for a given record.

This endpoint has no required params, as it merely forwards the form in the request body on to eXist for translation into a MODS record, which is passed back to Hydra.  To overwrite existing metadata for a given TEI record, post to this endpoint again.