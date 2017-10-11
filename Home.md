# Welcome to the PreisausschreibenApp wiki!

##fetching Data
### Enable CORS in CouchDB
* in Futon go to Tools - Configuration:  
httpd enable_cors = true  
scroll all the way down, click 'add a new section', then: section: cors, option: origins, value: *
* if using fetch api  
add to init object mode: 'cors', i.e. fetch( http://your.url?query&&string, {..., mode: 'cors', ... })
### Data Mocking
* Mocky.io:   
to enable CORS:   
add Custom Headers:   
Access-Control-Allow-Origin: *,   
Access-Control-Allow-Headers: Content-Type   
using fetch: add to init object: mode: 'cors' (see above)



