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

### check for comments on ausschreibende Institutionen ###
>function(doc) {
    if( doc.type === "preisausschreiben" ) {
        var temp = false;
        if ( doc.kommentare ) {
            for (var j = 0; j < doc.kommentare.length; j++) {
                if( doc.kommentare[j].thema === "ausschreibende Institution" ) {
                    temp = true;
                } 
            }
        }
        for ( var i = 0; i < doc.beteiligte.length; i++ ) {
            if( doc.beteiligte[i].rolle.indexOf( "Ausschreibende Institution" ) !== -1  ) {
                emit( doc._id, temp );
            }
        }
    }
}

### Participants Frequency ###
>function(doc) {
if (doc.type==="preisausschreiben") {
doc.beteiligte.map( function( b ) {
	  emit([b.identifier], 1);
} );}}

>function(doc) {
if(doc.type==="preisausschreiben") {
 doc.beteiligte.forEach( function(el) {
 emit( el.identifier[0], 1 );
 } );
}}

### Member of Jury without specific Context ###
>function(doc) {
if (doc.type === "preisausschreiben" ) {
  if (doc.hasOwnProperty('wettbewerbsgliederung') && doc.hasOwnProperty('auszeichnungen') ) {
   doc.auszeichnungen.forEach( function (t) { t.platzierungen.forEach( function(p) { p.platzierte.forEach( function(i) { emit(doc._id+i, 1); } ) }) } );
 }}
}

### Frequency of Members with a specific Role ('MäzenIn') ###
>function(doc) {
  if (doc.type==="preisausschreiben") {
    doc.beteiligte.forEach( function( el_beteiligter) {
        el_beteiligter.rolle.forEach( function ( el_rolle ) {
            if ( el_rolle==="MäzenIn" ) {
                emit(el_beteiligter.identifier[0], 1);
            }
        });
    });
  }
}

### Check Members for multiple Ids ###
>function(doc) {
    if( doc.type === "preisausschreiben" ) {
        for ( var i = 0; i < doc.beteiligte.length; i++ ) {
            if( doc.beteiligte[i].identifier.length > 1  ) {
                emit( doc._id, doc.beteiligte[i].name);
            }
        }
    }
}

### Check of Tasks of specific Type ('Performance') ###
>function(doc) {
if (doc.type==="preisausschreiben") {
if (!doc.reduzierteErfassung) {
var i;
for (i=0; i<doc.aufgaben.length;i++){
  if (doc.aufgaben[i].aufgabentyp === "Performance") {
  emit(null, i);
    }}}}}

### Sources for Competitions with only Overview Data ('reduzierte Eingabe') ### 
>function(doc) {
	if(doc.type==="preisausschreiben"&&doc.reduzierteErfassung===true) {
		for (var i = 0; i < doc.auszeichnungen.length; i++) {
			if (doc.auszeichnungen[i].auszeichnungsarten.length>=1&&doc.auszeichnungen[i].platzierungen.length<1) {
				emit(1, doc.quellen.map( function( quelle ) { return quelle.quellenangabe; } ));
				break;
			}
		}
	}
  }

### Conditions for Participation with Discription ###
>function(doc) {
 if (doc.type==="preisausschreiben") {
  if ( doc.teilnahmevoraussetzungen ) {
   doc.teilnahmevoraussetzungen.forEach( function (tv) { if ( tv.kriterium.length>1 ) {emit(tv.kriterium, tv.beschreibung); }  } ) 
  }
 }
}

### Watching for specified Terms ###
>function(doc) {
           var tokens;
	   var terms = ['stil', 'triumph','heroisch', 'jubel', 'heiter',
		'anmut', 'lebhaft', 'ernst', 'festlich','andacht',
		'andächtig','komisch','komik','comique','grandios',
		'magnifique', 'melancholi', 'froh', 'fröhlich','lustig',
		'wild','mannhaft','kräftig','kraft','volksthüml','volkstüm',
		'vaterländ','patriotisch','mannhaft',' nation','gefühl',
		'fühl','stimmung','mood',' lieb','humor','sentiment',
		'charakterist','pastoral','exoti','türkisch','ungar',
		'unterhalt','religiös',
		'erhaben','märchen','stark','stärk','gesund',' rein'];
           if ( doc.type==="preisausschreiben" ) {
                var docstring = JSON.stringify( doc );
                tokens = docstring.replace(/{"(\w+)":|,"(\w+)":/g,",").toLowerCase().split(/[^A-Z0-9\x7f-\xff\-_]+/i);
                tokens = tokens.sort().filter( function( elm, i, a ) { return !i||elm!=a[i-1];
                } );
		for (var j = tokens.length - 1; j>0; j-- ) {
	          for ( var k = terms.length-1; k>-1; k-- ) {
                   if (tokens[j].indexOf(terms[k]) !== -1 ) {
		   emit ( tokens[j], terms[k] );}
		 }
		}                
            }
        }

### Check if value in array of participants (teilnehmer) for a contribution (leistung) has the same length as a CouchDB identifier
```javascript
    function(doc) {
        if (doc.type==="preisausschreiben"&&doc.hasOwnProperty("teilnehmerleistungen")) {
           var hit = false;
           doc.teilnehmerleistungen.forEach( function(leistung) { if(leistung.teilnehmer&&Array.isArray(leistung.teilnehmer)) { leistung.teilnehmer.forEach( function(tn) { if(tn.length<32)hit=true  }) } } );
           if (hit) emit(null, 1);
         }
        }
```

### all contests belonging to a series
```javascript
function(doc) {
	if(doc.type === "serie") {
	var i;
	for ( i=0; i < doc.bezeichnung.length; i++ ) {
		emit( doc.bezeichnung[i], doc.bezeichnung );
	}
	
	emit ( doc._id, doc.bezeichnung)

	var tokens = doc.bezeichnung;

	tokens = JSON.stringify( tokens );
	tokens = tokens.toLowerCase().split(/[^A-Z0-9\x7f-\xff\-_]+/i);

	tokens = tokens.sort().filter( function( elm, i, a ) { return !i||elm!=a[i-1]; } );

	tokens.forEach( function( element ) {	
			emit( element, doc.bezeichnung );
	} );

	}
}``` 