### Check for contests with .datumszusatz > 25 Chars ###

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

### Same as above; only unique contests ###
`function(doc) {
	if(doc.type==="preisausschreiben"&&doc.reduzierteErfassung===true) {
		for (var i = 0; i < doc.auszeichnungen.length; i++) {
			if (doc.auszeichnungen[i].auszeichnungsarten.length>=1&&doc.auszeichnungen[i].platzierungen.length<1) {
				emit(1, doc.quellen.map( function( quelle ) { return quelle.quellenangabe; } ));
				break;
			}
		}
	}
  }`

### tasks without association to subcompetitions ###
>function(doc) {
if(doc.type==="preisausschreiben"&&doc.hasOwnProperty('wettbewerbsgliederung'))
  if( doc.aufgaben.filter( function (a) { return ( !a.hasOwnProperty('wettbewerbskontext') );  }  ).length > 0 ) { emit(null, 1); }
}

### Members of the jury without association with subcompetition ###
>function(doc) {
if (doc.type === "preisausschreiben" ) {
  if (doc.hasOwnProperty('wettbewerbsgliederung') && doc.hasOwnProperty('beteiligte') ) {
   doc.beteiligte.forEach( function (b) { if(b.rolle.indexOf('Jurymitglied')>-1 && !b.hasOwnProperty('wettbewerbskontext')) { emit(null, 1); } }  );
 }}
}

### 
>{
   "ausInst": {
       "map": "function(doc) {\n    if( doc.type === \"preisausschreiben\" ) {\n        var temp = false;\n        if ( doc.kommentare ) {\n            for (var j = 0; j < doc.kommentare.length; j++) {\n                if( doc.kommentare[j].thema === \"ausschreibende Institution\" ) {\n                    temp = true;\n                } \n            }\n        }\n\n        for ( var i = 0; i < doc.beteiligte.length; i++ ) {\n            if( doc.beteiligte[i].rolle.indexOf( \"Ausschreibende Institution\" ) !== -1  ) {\n                emit( doc._id, temp );\n            }\n        }\n    }\n}"
   },
   "corpregierung": {
       "map": "function( doc ) {\n    if( doc.type === \"corporation\" && doc.art === \"Regierungsinstitution\" ) {\n        emit(null,null);\n    }\n} "
   },
   "corpstaedte": {
       "map": "function( doc ) {\n    if( doc.type === \"corporation\" && doc.art === \"Städte/Gemeinden\" ) {\n        emit(null,null);\n    }\n} "
   },
   "corpkirchl": {
       "map": "function( doc ) {\n    if( doc.type === \"corporation\" && doc.art === \"Kirchliche Institution\" ) {\n        emit(null,null);\n    }\n} "
   },
   "corpmilit": {
       "map": "function( doc ) {\n    if( doc.type === \"corporation\" && doc.art === \"militärische Institution\" ) {\n        emit(null,null);\n    }\n} "
   },
   "multid": {
       "map": "function(doc) {\n    if( doc.type === \"preisausschreiben\" ) {\n\n        for ( var i = 0; i < doc.beteiligte.length; i++ ) {\n            if( doc.beteiligte[i].identifier.length > 1  ) {\n                emit( doc._id, doc.beteiligte[i].name);\n            }\n        }\n    }\n}"
   },
   "zusammengefasste": {
       "map": "function(doc) {\n  if (doc.zusammengefassteKonkurrenzgruppen) {\n    emit( null, 1 );\n}\n}"
   },
   "performance": {
       "map": "function(doc) {\n\nif (doc.type===\"preisausschreiben\") {\nif (!doc.reduzierteErfassung) {\nvar i;\nfor (i=0; i<doc.aufgaben.length;i++){\n  if (doc.aufgaben[i].aufgabentyp === \"Performance\") {\n  emit(null, i);\n    }\n  }\n}}\n}"
   },
   "meistgelinkt": {
       "map": "function(doc) {\nif(doc.type===\"preisausschreiben\") {\n  \n doc.beteiligte.forEach( function(el) {\n emit( el.identifier[0], 1 );\n } );\n\n}\n}",
       "reduce": "_sum"
   },
   "maezeninnen": {
       "map": "function(doc) {\n  if (doc.type===\"preisausschreiben\") {\n    doc.beteiligte.forEach( function( el_beteiligter) {\n        el_beteiligter.rolle.forEach( function ( el_rolle ) {\n            if ( el_rolle===\"MäzenIn\" ) {\n                emit(el_beteiligter.identifier[0], 1);\n            }\n        });\n    });\n  }\n}",
       "reduce": "_sum"
   },
   "nrofpa": {
       "map": "function(doc) {\nif (doc.type===\"preisausschreiben\")\n  emit(null, 1);\n}",
       "reduce": "_sum\n"
   },
   "nrofpers": {
       "map": "function(doc) {\nif (doc.type===\"person\")\n  emit(null, 1);\n}",
       "reduce": "_sum\n"
   },
   "nrofcorp": {
       "map": "function(doc) {\nif (doc.type===\"corporation\")\n  emit(null, 1);\n}",
       "reduce": "_sum\n"
   },
   "reducedEntriesPlus": {
       "map": "function(doc) {\n\tif(doc.type===\"preisausschreiben\"&&doc.reduzierteErfassung===true) {\n\t\tfor (var i = 0; i < doc.auszeichnungen.length; i++) {\n\t\t\tif (doc.auszeichnungen[i].auszeichnungsarten.length>=1&&doc.auszeichnungen[i].platzierungen.length<1) {\n\t\t\t\temit(1, doc.quellen.map( function( quelle ) { return quelle.quellenangabe; } ));\n\t\t\t\tbreak;\n\t\t\t}\n\t\t}\n\t}\n  }"
   },