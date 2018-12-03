### How to export all data from CouchDB into a file preisausschreibendb.json
* curl -X GET http://dev.cceh.uni-koeln.de:5984/preisausschreiben/_all_docs\?include_docs\=true > /[your directory]/preisausschreibendb.json
To import into couchdb again, data needs to be transformed. The docs from each value of each row need to be put into an array of docs in an object:
```json
{
 "docs": [...]
}
```