* curl -XGET "dev.cceh.uni-koeln.de:10176"
* curl -XGET "dev.cceh.uni-koeln.de:10176/_cat/indices"
* curl -XPOST "dev.cceh.uni-koeln.de:10176/couch1/_search?pretty"

* curl -XDELETE "dev.cceh.uni-koeln.de:10176/couch3"
* curl -XPUT "dev.cceh.uni-koeln.de:10176/couch3" -d'{"settings":{"index.mapping.ignore_malformed": true}}' 
* curl -XPUT "dev.cceh.uni-koeln.de:10176/couch2/_mapping/contest" -d'

when loading documents into elasticsearch with couch2elastic4sync some documents are missing:
first example 4e01325f487dfba0bb454f4f05201807