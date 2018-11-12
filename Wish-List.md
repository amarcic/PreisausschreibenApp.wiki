## ToDo
* SustainLife draft read and confirm/change
* Deployment of index.html and bundle.js from server (instead of couchdb)
* Licence (CCby) (whole team or core team) (CC for code and CC for data)

* Authentification (for auth workflow with React Router 4 see: https://reacttraining.com/react-router/web/example/auth-workflow) (not needed)
* Red Hat Init Script (incl. headers) (done)
* Connect CouchDB to ElasticSearch
* Change PreisausschreibenApp to use ElasticSearch api
* Fonts: suggestions by Arjan: calluna, https://typekit.com/fonts/calluna, https://typekit.com/fonts/calluna-sans
* Ant theme customisation
* Data Store
* Abtraction of Data Fetching (abstracted into a HoC, needs fine tuning and options)
* Add CouchDb Queries to the Data Fetching HoC
* Conect the Data Fetching HoC to CouchDB
* Make Nice URLs for Data Pages
* Discuss Page Content with Team (28.11.17, 11:00)
* Prepare Topics for Extension of Project (Verlängerungsantrag)
* Move Menu Item for Visualisations away from Top Menu
* Card for Random Items from the Preisausschreiben Data Set
* Dynamic Data Display
* Server Configuration: for dynamic routes to still find the bundle.js (for now path is absolute in index.html)
## Fetching Data
### Enable CORS in CouchDB
* in Futon go to Tools - Configuration:  
httpd enable_cors = true  
scroll all the way down, click 'add a new section', then: section: cors, option: origins, value: *
* if using fetch api  
add to init object mode: 'cors', i.e. fetch( http://your.url?query&&string, {..., mode: 'cors', ... })
### Data Mocking
* Mocky.io:   
to enable CORS:   
add Custom Headers:   
Access-Control-Allow-Origin: *,   
Access-Control-Allow-Headers: Content-Type   
using fetch: add to init object: mode: 'cors' (see above)
### Promises in React
* React-Promise npm Module: https://github.com/capaj/react-promise   
* how to render promise in react: https://gist.github.com/hex13/6d46f8b54631871ea8bf87576b635c49   
* display remote data using fetch: https://www.fullstackreact.com/30-days-of-react/day-16/
* good overview on fetching data in React with fetch (promises): https://www.robinwieruch.de/react-fetching-data/
* higher oder components (HOC) for state management and data fetching: http://natpryce.com/articles/000814.html
## React
### Higher Order Components (HOC)
see:   
* http://jamesknelson.com/structuring-react-applications-higher-order-components/   
* https://www.robinwieruch.de/gentle-introduction-higher-order-components/
### Conditional Rendering of React Components
see: https://www.robinwieruch.de/conditional-rendering-react/
### Passing props into Routes in React Router 4 using render
* https://stackoverflow.com/questions/44255415/passing-props-to-component-in-react-router-v4
* https://reacttraining.com/react-router/web/api/Route/render-func
## Ant Design
* Ant's React Component: https://github.com/react-component
* On styling react apps with ant design (+ pure react forms): https://medium.com/@yoniweisbrod/styling-react-applications-with-ant-design-92b742aab0b0
* ant theme customisation (with less): https://medium.com/@GeoffMiller/how-to-customize-ant-design-with-react-webpack-the-missing-guide-c6430f2db10f
## ngrok Tunnel for React App
* use: ngrok http 8080 -host-header="localhost:8080"  
(to avoid Invalid Host Header error)
## ElasticSearch
* ElasticSearch is available at the CCeH in version 1.3 (very old)
* CouchDB River Plugin is available for ES 1.3: https://github.com/elastic/elasticsearch-river-couchdb
* Rivers are deprecated, so future maintenance is implied when using a river plugin
* Alternative to River Plugins is Logstash: https://www.elastic.co/guide/en/logstash/current/plugins-inputs-couchdb_changes.html
* Alternative to River Plugin and setting up Logstash is couch2elastic4sync (node process): https://www.npmjs.com/package/couch2elastic4sync (what do we need for continuous synchronisation?)
* on CouchDB changes feed: http://guide.couchdb.org/draft/notifications.html
* Connecting CouchDB to ElasticSearch in January
* Looking for Mock ES API to test the App
* planned workflow (after meeting with Gioele):
1. ElasticSearch 1.7.x will be installed in 2.2018
2. local couch2elastic4sync installation to test indexing of couchdb data with ElasticSearch 
3. when workflow is established, we'll make cron job to automate the task
* Spelling Normalisation before Indexing?
## UI (React AntDesign)
* Bug: wenn man von der Landingpage zur Suchseite wechselt, wird in der Suchbox die Kollectionsauswahl zurück auf Preisausschreiben gestellt, der vorher verwendete Wert aber beibehalten. Konsistent machen.
* Collapsable Headlines for Data Display
* Use Modal for when displaying Person Data from the Contest Overview Page (ContestPage Component needs to be stateful)
* ContestPage Component needs to be broken down to smaller Components and recomposed from them
* Events and Participants need to be filterable
* Display all Data for a Part of the Competition in context
* Make Participants on the ContestPage a Table (instead of List) to make it filterable and sortable
## Data Visualization
Maps and Timelines to project data on
### Maps
*http://www.naturalearthdata.com/

## Public Dev Version
### netlify
https://app.netlify.com/sites/infallible-spence-39a113/overview