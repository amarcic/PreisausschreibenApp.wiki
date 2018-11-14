* curl -XGET "dev.cceh.uni-koeln.de:10176"
* curl -XGET "dev.cceh.uni-koeln.de:10176/_cat/indices"
* curl -XPOST "dev.cceh.uni-koeln.de:10176/couch1/_search?pretty"

* curl -XDELETE "dev.cceh.uni-koeln.de:10176/couch3"
* curl -XPUT "dev.cceh.uni-koeln.de:10176/couch3" -d'{"settings":{"index.mapping.ignore_malformed": true}}' 
* curl -XPUT "dev.cceh.uni-koeln.de:10176/couch2/_mapping/contest" -d'

when loading documents into elasticsearch with couch2elastic4sync some documents are missing:
first example 4e01325f487dfba0bb454f4f05201807

## Mapping
`{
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
}`