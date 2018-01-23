### Check for contests with datumszusatz > 25 Chars
`function(doc) {
if (doc.type==="preisausschreiben") {
		doc.ereignisse.forEach( function(ereignis) { if (ereignis.zeit.datumszusatz.length > 25) emit(null, 1); }  )
	}
  
}`