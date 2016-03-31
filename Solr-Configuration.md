By default, Solr does not autoCommit documents to disc.

Without the use of a Solrizer Daemon or other such software, it is essential to configure Solr to use autoCommit. Autocommit must be set in the solrconfig.xml and solrcore.properties files for each core.

Check out [https://wiki.apache.org/solr/SolrConfigXml#Update_Handler_Section](https://wiki.apache.org/solr/SolrConfigXml#Update_Handler_Section) for more information on this setting.

For TAPASdev.neu.edu, we have currently set development-core (for rails app) to have a maxDocs of 1 and maxTime of 120000ms (2 seconds). This is to guarantee that each document is committed to disc. Since TAPAS is low traffic at this point in time, it is safe.

```
     <autoCommit>
       <maxDocs>1</maxDocs>
       <maxTime>120000</maxTime>
     </autoCommit>

    <!-- SoftAutoCommit

         Perform a 'soft' commit automatically under certain conditions.
         This commit avoids ensuring that data is synched to disk.

         maxDocs - Maximum number of documents to add since the last
                   soft commit before automaticly triggering a new soft commit.

         maxTime - Maximum amount of time in ms that is allowed to pass
                   since a document was added before automaticly
                   triggering a new soft commit.
      -->

     <autoSoftCommit>
       <maxDocs>1</maxDocs>
       <maxTime>1000</maxTime>
     </autoSoftCommit>```