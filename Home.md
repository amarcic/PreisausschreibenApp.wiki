# Welcome to the PreisausschreibenApp wiki!

# Enable CORS in CouchDB
* in Futon go to Tools - Configuration: 
** httpd enable_cors = true
** scroll all the way down, click 'add a new section', then: section: cors, option: origins, value: *
* if using fetch api
** add to init object mode: 'cors', i.e. fetch( http://your.url?query&&string, {..., mode: 'cors', ... })


