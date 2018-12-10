* curl -XGET "dev.cceh.uni-koeln.de:10176"
* curl -XGET "dev.cceh.uni-koeln.de:10176/_cat/indices"
* curl -XPOST "dev.cceh.uni-koeln.de:10176/couch1/_search?pretty"

* curl -XDELETE "dev.cceh.uni-koeln.de:10176/couch3"
* curl -XPUT "dev.cceh.uni-koeln.de:10176/couch3" -d'{"settings":{"index.mapping.ignore_malformed": true}}' 
[all malformed data has been corrected; this setting is no longer used]
* curl -XPUT "dev.cceh.uni-koeln.de:10176/couch2/_mapping/contest" -d'

when loading documents into elasticsearch with couch2elastic4sync some documents are missing:
(first example 4e01325f487dfba0bb454f4f05201807)
current example ee3c9b5fc20e680849f789a1ae0eb0e2

## Mapping
(the mapping needs to be changed; arrays of objects need to be mapped as type: "nested" ; mapped like this in arrays of objects values loose context of their object; see: https://www.monterail.com/blog/how-to-index-objects-elasticsearch)
```json
{
      "contest" : {
        "properties" : {
          "_rev" : {
            "type" : "string"
          },
          "anlass" : {
            "type" : "string"
          },
          "aufgaben" : {
            "properties" : {
              "aufgabentyp" : {
                "type" : "string"
              },
              "spezifizierung" : {
                "type" : "string"
              },
              "systematik" : {
                "type" : "string"
              },
              "wettbewerbskontext" : {
                "type" : "string"
              }
            }
          },
          "auszeichnungen" : {
            "properties" : {
              "auszeichnungsarten" : {
                "type" : "string"
              },
              "platzierungen" : {
                "properties" : {
                  "beschreibung" : {
                    "type" : "string"
                  },
                  "platzierte" : {
                    "type" : "string"
                  },
                  "rang" : {
                    "type" : "string"
                  }
                }
              },
              "wettbewerbskontext" : {
                "type" : "string"
              }
            }
          },
          "beteiligte" : {
            "properties" : {
              "anmerkung" : {
                "type" : "string"
              },
              "identifier" : {
                "type" : "string"
              },
              "kollaboration" : {
                "type" : "string"
              },
              "name" : {
                "type" : "string"
              },
              "rolle" : {
                "type" : "string"
              },
              "wettbewerbskontext" : {
                "type" : "string"
              }
            }
          },
          "bezeichnung" : {
            "type" : "string"
          },
          "ereignisse" : {
            "properties" : {
              "ausgefallen" : {
                "type" : "boolean"
              },
              "beschreibung" : {
                "type" : "string"
              },
              "ereignistyp" : {
                "type" : "string"
              },
              "ort" : {
                "properties" : {
                  "ortsname" : {
                    "type" : "string"
                  },
                  "ortszusatz" : {
                    "type" : "string"
                  }
                }
              },
              "wettbewerbskontext" : {
                "type" : "string"
              },
              "zeit" : {
                "properties" : {
                  "bis" : {
                    "type" : "string"
                  },
                  "datum" : {
                    "type" : "string"
                  },
                  "datumszusatz" : {
                    "type" : "string"
                  },
                  "esDateRange" : {
                    "properties" : {
                      "end" : {
                        "type" : "date",
                        "format" : "dateOptionalTime"
                      },
                      "start" : {
                        "type" : "date",
                        "format" : "dateOptionalTime"
                      }
                    }
                  },
                  "von" : {
                    "type" : "string"
                  }
                }
              }
            }
          },
          "ergaenzungen" : {
            "type" : "string"
          },
          "formalia" : {
            "type" : "string"
          },
          "kommentare" : {
            "properties" : {
              "text" : {
                "type" : "string"
              },
              "thema" : {
                "type" : "string"
              }
            }
          },
          "notizen" : {
            "properties" : {
              "autorIn" : {
                "type" : "string"
              },
              "datumLast" : {
                "type" : "string"
              },
              "text" : {
                "type" : "string"
              }
            }
          },
          "quellen" : {
            "properties" : {
              "korpus" : {
                "type" : "boolean"
              },
              "quellenangabe" : {
                "type" : "string"
              }
            }
          },
          "reduzierteErfassung" : {
            "type" : "boolean"
          },
          "schlagwoerter" : {
            "type" : "string"
          },
          "serienzuordnung" : {
            "properties" : {
              "serienBezeichnung" : {
                "type" : "string"
              },
              "serienId" : {
                "type" : "string"
              },
              "serienNr" : {
                "type" : "long"
              }
            }
          },
          "teilnahmevoraussetzungen" : {
            "properties" : {
              "beschreibung" : {
                "type" : "string"
              },
              "kriterium" : {
                "type" : "string"
              },
              "wettbewerbskontext" : {
                "type" : "string"
              }
            }
          },
          "teilnehmerInnenzahl" : {
            "properties" : {
              "anmerkung" : {
                "type" : "string"
              },
              "anzahl" : {
                "type" : "long"
              },
              "wettbewerbskontext" : {
                "type" : "string"
              }
            }
          },
          "teilnehmerleistungen" : {
            "properties" : {
              "beschreibung" : {
                "type" : "string"
              },
              "teilnehmer" : {
                "type" : "string"
              }
            }
          },
          "type" : {
            "type" : "string"
          },
          "wettbewerbsgliederung" : {
            "type" : "string"
          }
        }
      }
}
```

## Synchronisation between CouchDB and ElasticSearch
Node Script couch2elastic4sync is used to load data into ElasticSearch for indexing. Dates are transformed and geodata is added with javascript functions (see below).

### config JSON for couch2elastic4sync
``` json
{
    "database": "http://username:coolsecretpassword@dev.cceh.uni-koeln.de:5984/preisausschreiben",
    "elasticsearch": "http://dev.cceh.uni-koeln.de:10176/couch3/contest",
    "mapper": "./mappertest.js"
}
```
### Date Transformation for Indexing
```js
module.exports = function (doc) {
    if (doc.type==="preisausschreiben")
      {
        if (doc.hasOwnProperty("ereignisse") ) {
          doc["esStart"]="2000-12-31";
          doc["esEnd"]="1700-01-01";
          doc.ereignisse.forEach( function(event,index,events) {
            if(event.hasOwnProperty("zeit")) {
              if(event.zeit.hasOwnProperty("datum")){
                var date = event.zeit.datum.split("-");
                if(date[1]==="00") {
                  events[index].zeit["esDateRange"]={start: date[0]+"-01-01", end: date[0]+"-12-31"};
                }
                else {
                  if(date[2]==="00") {
                    events[index].zeit["esDateRange"]={start: date[0]+"-"+date[1]+"-"+"01", end: date[0]+"-"+date[1]+"-"+(date[1]==="04"||date[1]==="06"||date[1]==="09"||date[1]==="11"? "30" : ( date[1]==="02"? "28" : "31" ) )};
                  }
                  else {
                    events[index].zeit["esDateRange"]={start: event.zeit.datum, end: event.zeit.datum};
                  }
                } 
              } else {
                if(event.zeit.hasOwnProperty("von")) {
                  var date = event.zeit.von.split("-");
                  events[index].zeit["esDateRange"]={};
                  if(date[1]==="00") {
                    events[index].zeit.esDateRange["start"]= date[0]+"-01-01";
                  } else {
                    if(date[2]==="00") {
                      events[index].zeit.esDateRange["start"]= date[0]+"-"+date[1]+"-01";
                    } else
                    { events[index].zeit.esDateRange["start"]= event.zeit.von; }
                  } 
                }
                if(event.zeit.hasOwnProperty("bis")) {
                  var date = event.zeit.bis.split("-");
                  if(!events[index].zeit.hasOwnProperty("esDateRange")) { events[index].zeit["esDateRange"]={}; }
                  if(date[1]==="00") {
                    events[index].zeit.esDateRange["end"] = date[0]+"-12-31" ;
                  } else {
                    if(date[2]==="00") {
                      events[index].zeit.esDateRange["end"]= date[0]+"-"+date[1]+"-"+(date[1]==="04"||date[1]==="06"||date[1]==="09"||date[1]==="11"? "30" : ( date[1]==="02"? "28" : "31" ) ) ;
                    } else
                    { events[index].zeit.esDateRange["end"]= event.zeit.bis; }
                  }     
                }
              }
            if(events[index].zeit.esDateRange.start<doc.esStart) { doc.esStart=events[index].zeit.esDateRange.start; }
            if(events[index].zeit.esDateRange.end>doc.esEnd) { doc.esEnd=events[index].zeit.esDateRange.end; }
            }
          }
          );
        }
        return doc;
      }
    }
```