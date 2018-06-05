## crash

Regelmäßig mit Abweichungen
Normalfall: Sonntag auf Montag zwischen 00:00 und 1:00

## Konfiguration:

* Version: CouchDB 1.6.1
* Erlang: R4B01

## configuration files
### couchdb

file for default configuration
/var/local/couchdb/etc/couchdb/default.ini

file for local(custom) configuration (changes to default.ini)
/var/local/couchdb/etc/couchdb/local.ini
[hier kann man u.a. logging auf debug level schalten; auch einzelne Module; aber ich vermute, dass Erlang kein 'Modul' von couchdb ist]


### Erlang Start (and error log), HEART und RESTART Einstellungen
einige Informationen aus /var/local/couchdb/bin/couchdb

>start_memsup false \
     start_cpu_sup false \
     disk_space_check_interval 1 \
     disk_almost_full_threshold 1"
ERL_START_OPTIONS="$ERL_OS_MON_OPTIONS -sasl errlog_type error +K true +A 4"
HEART_BEAT_TIMEOUT=11
HEART_COMMAND="/var/local/couchdb/bin/couchdb -k"
INTERACTIVE=false
KILL=false
PLUGINS_DIR=/var/local/couchdb/lib/couchdb/plugins
LOCAL_CONFIG_DIR=/var/local/couchdb/etc/couchdb/local.d
LOCAL_CONFIG_FILE=/var/local/couchdb/etc/couchdb/local.ini
PID_FILE=/var/local/couchdb/var/run/couchdb/couchdb.pid
RECURSED=false
RESET_CONFIG=true
RESPAWN_TIMEOUT=0
SCRIPT_ERROR=1
SCRIPT_OK=0
SHUTDOWN=false
STDERR_FILE=couchdb.stderr
STDOUT_FILE=couchdb.stdout

An dieser Stelle ist RESPAWN_TIMEOUT=0

Dann gibt es noch /var/local/couchdb/etc/default/couchdb

dort steht

>couchdb_RESPWN_TIMEOUT=5
>(# Sourced by init script for configuration)



## relevant info on this issue
https://issues.apache.org/jira/browse/COUCHDB-1917