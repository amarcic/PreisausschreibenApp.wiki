### Check for contests with .datumszusatz > 25 Chars
couchdb map function
`function(doc) {
if (doc.type==="preisausschreiben") {
		doc.ereignisse.forEach( function(ereignis) { if (ereignis.zeit.datumszusatz.length > 25) emit(null, 1); }  )
	}
  
}`