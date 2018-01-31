### Check for contests with .datumszusatz > 25 Chars ###
couchdb map function
`function(doc) {
if (doc.type==="preisausschreiben") {
		doc.ereignisse.forEach( function(ereignis) { if (ereignis.zeit.datumszusatz.length > 25) emit(null, 1); }  )
	}
  
}`


### Check for contests with reduced data entries with specified award types but without rank information ###
`function(doc) {
  if(doc.type==="preisausschreiben"&&doc.reduzierteErfassung===true) {
	doc.auszeichnungen.map( function( award ) {
		if (award.auszeichnungsarten.length>=1&&award.platzierungen.length<1) { 
emit(1,1)}
}	
);
}
}`