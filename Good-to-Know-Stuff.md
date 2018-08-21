# CouchDB
## Speed up List Functions
There exist several tricks to speed up _list functions. (source: https://stackoverflow.com/questions/38506958/couchdb-slow-list-function)
1. Make your list and map functions live in two different design docs, to ensure they run in different SpiderMonkey instances.
1. Send response in large chunks, tens or even hundreds of kilobytes. Find out optimal chunk size: too large chunks are bad in terms of TTFB and memory consumption, small chunks produce IO overhead between SM and Erlang.
1. Minimize overhead of Storage->Erlang->JS serialize/deserialize. Make your map function emit strings that are serialized JSON and parse each row‘s JSON inside your list fn from a plain string. The more simple structure you pass to Erlang, the less time is spent at Erlang side to process it and pass to SM. 
 
You can also use cache approach, but you must clearly understand what you‘re doing. Read more details [here](http://mail-archives.apache.org/mod_mbox/couchdb-couchapp/201605.mbox/browser).
