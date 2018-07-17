

## crash

Regelmäßig mit Abweichungen  
Normalfall: Sonntag auf Montag zwischen 00:00 und 1:00
[crash seems to happen at exacty 00:30. Indicates it is a scheduled event causing it.] not reliable

## Logs
/var/local/couchdb/var/log/couchdb/couch.log  
no trace of the regular crashes  
(but you can see when couchdb gets started, so the pattern mentioned above can be retraced)  

erlang crash dump
//var/local/couchdb/bin/erl_crash.dump

in couchdb.stderr  
(old sample since I do not know where the new logs go)
>heart_beat_kill_pid = 603  
heart_beat_timeout = 11  
heart: Mon May 14 21:11:21 2018: heart-beat time-out.  
heart: Mon May 14 21:11:22 2018: Executed "/var/local/couchdb/bin/couchdb -k". Terminating.  

>heart_beat_kill_pid = 17572  
heart_beat_timeout = 11  
heart: Tue May 15 15:21:00 2018: Erlang has closed.  
heart: Tue May 15 15:21:01 2018: Executed "/var/local/couchdb/bin/couchdb -k". Terminating.  

## Konfiguration:

* Version: CouchDB 1.6.1
* Erlang: R14B01 (in /var/local/couchdb/lib/erlang von mir kompiliert und installiert)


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

**setting HEART_BEAT_TIMEOUT from 11 to 360 seconds
I have changed the value of HEART_BEAT_TIMEOUT in /var/local/couchdb/bin/couchdb from 11 to 360 (17.07.2018)
Mail from Cogel hat angedeutet, dass ein Heart_Beat_Timeout von 11 Sekunden zu kurz sein könnte

**setting RESPAWN_TIMEOUT=5 in /var/local/couchdb/bin/couchdb did not solve the problem**
veraltet:
I have set (06.06.18) RESPAWN_TIMEOUT=5 in /var/local/couchdb/bin/couchdb 
(An dieser Stelle ist RESPAWN_TIMEOUT=0  
hier wird empfohlen, den Wert von RESPAWN_TIMEOUT auf 5 zu setzen: https://stackoverflow.com/questions/4488489  /couchdb-heart-beat-time-out  
Es gibt aber noch /var/local/couchdb/etc/default/couchdb  
und dort steht:  
>COUCHDB_RESPAWN_TIMEOUT=5
>(# Sourced by init script for configuration)  
)

zu Erlang Heart:
http://erlang.org/doc/man/heart.html

## PID-File
path: /var/local/couchdb/var/run/couchdb/couchdb.pid  
getestet: die aktuelle Prozess-Id wird korrekt eingetragen.

## relevant related info/issues:
https://issues.apache.org/jira/browse/COUCHDB-1917  
fix from this discussion: https://build.opensuse.org/package/view_file/server:database/couchdb/couchdb-1.6.1-fix-restart.patch?rev=bd081d78379f6ef4ccf2ce96b0bf5aee

## How to Interpret the Erlang Crash Dumps
http://erlang.org/doc/apps/erts/crash_dump.html

## maybe relevant, maybe not
the original reason heart was used by couchdb and how it did not work as expected (2007)  
http://jan.prima.de/plok/archives/111-Standing-in-the-way-of-control-and-looking-for-help.html

## random observations:
wir haben die ursprünglichen Erfolgs- und Fehlermeldungen im init-Skript teilweise auskommentiert (habe ich wieder geändert, aber die Änderung nicht von Cogel in /etc/init.d/ übertragen lassen). Auch in anderen Konfigurationsfiles werden SCRIPT_OK, SCRIPT_ERROR, etc verwendet.