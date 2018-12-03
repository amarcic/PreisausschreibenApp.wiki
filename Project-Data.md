### Import/Export of data
* to export all data from CouchDB into a file preisausschreibendb.json:  
 `curl -X GET http://dev.cceh.uni-koeln.de:5984/preisausschreiben/_all_docs\?include_docs\=true > /[your directory]/preisausschreibendb.json`
* To import into couchdb again, data needs to be transformed. The "doc" objects from each row from the preisausschreibendb.json need to be put into an array named "docs" in an object.   
If the data from preisausschreibendb is assigned (after parsing it with JSON.parse()) to a variable called "data" you can:
```javascrip
let result = { docs: [] }
data.rows.forEach( row => result.docs.push(row.doc) );
let resultJson = JSON.stringify(result);
```
after that you can go:
`curl -d @preisausschreibendb.json -H "Content-type: application/json" -X POST http://dev.cceh.uni-koeln.de:5984/[newdatabase]/_bulk_docs`