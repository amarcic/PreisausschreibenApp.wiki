

## crash

Regelmäßig mit Abweichungen  
Normalfall: Sonntag auf Montag zwischen 00:00 und 1:00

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

**setting HEART_BEAT_TIMEOUT from 11 to 360 seconds**  
I have changed the value of HEART_BEAT_TIMEOUT in /var/local/couchdb/bin/couchdb from 11 to 360 (17.07.2018)  
Mail from Cogel (see below) suggested a Heart_Beat_Timeout of 11 seconds might be a tad short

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
raising the heart beat timeout seems to have helped to avoid couchdb's silent crashing. But what has not been solved is the question why the process is not respawned after the crash. Most probably the following descibes the reason and provides a fix:
>I believe I have finally figured out the root cause of this. It's the exec 1>& line in the start_couchdb function in /usr/bin/couchdb (bin/couchdb.tpl.in in the source tree). This closes STDOUT, but then if the erlang process crashes or is killed via couchdb -k, it proceeds to the next bit of code which attempts to cat the message Apache CouchDB crashed to STDOUT, and fails because it's already closed. At this point bash attempts to write cat: standard output: Bad file descriptor to STDERR before quitting altogether due to the -e option at the top of the script; however noone ever sees that error because STDERR is also closed by the exec 2>&- line.

>This reinforces my belief that it's very often bad practice to close STDOUT/STDERR or redirect them to /dev/null since this can hide critical issues.

>So a simple fix is to change those lines to

>    exec 1>&/var/log/couchdb/daemon-stdout.log
>    exec 2>&/var/log/couchdb/daemon-stderr.log

>or similar. A worse solution would be to ditch the cat which outputs the crash message, but that sounds like a really bad idea to me.

>Of course this doesn't solve the underlying problem that erlang sometimes mysteriously hangs/dies, but at least it ensures the bandaid will work.

>BTW whilst increasing the heartbeat timeout will decrease CouchDB's sensitivity to system-level "jitter", it will also mean it takes longer to recover when things really go wrong.  
(source: https://issues.apache.org/jira/browse/COUCHDB-1917)
  
fix from this discussion: https://build.opensuse.org/package/view_file/server:database/couchdb/couchdb-1.6.1-fix-restart.patch?rev=bd081d78379f6ef4ccf2ce96b0bf5aee

## How to Interpret the Erlang Crash Dumps
http://erlang.org/doc/apps/erts/crash_dump.html

## maybe relevant, maybe not
the original reason heart was used by couchdb and how it did not work as expected (2007)  
http://jan.prima.de/plok/archives/111-Standing-in-the-way-of-control-and-looking-for-help.html

## random observations:
wir haben die ursprünglichen Erfolgs- und Fehlermeldungen im init-Skript teilweise auskommentiert (habe ich wieder geändert, aber die Änderung nicht von Cogel in /etc/init.d/ übertragen lassen). Auch in anderen Konfigurationsfiles werden SCRIPT_OK, SCRIPT_ERROR, etc verwendet.

## Mail from Cogel on 17.07.2018

>Heart Beat... das klingt nach einem Cluster... Haben Sie den Heartbeat Timeout wirklich auf 11 Sekunden gestellt?

>Ihnen ist schon klar, daß es auf VMs schon mal zu mehr oder weniger langen 'Hängern' kommen kann? Meist passiert das, wenn eine VM migriert wird oder wenn ein Snapshot angelegt bzw. aufgelöst wird (letzteres geschieht auch, wenn eine VM migriert wird). Unsere Umgebung ist z.B. so konfiguriert, daß zwecks Lastverteilung in einem VMware Cluster (i.d.R. zwischen 3 und 7 Hosts) Gäste automatisch zwischen ESX Hosts verschoben werden.

>Auch das normale Scheduling von VMware kann hin und wieder zu Latenzen führen, die die Uhr in der VM kurz aus dem Takt werfen. Einfach durch die Umschaltzeiten zwichen den VMs. Besonders wenn der darunter liegende ESX Host unter Last ist.
So ein Heartbeat funktioniert häufig über das Schreiben von Zeitmarken auf Platte.
Wenn die Uhr nun außer Tritt gerät und dann durch NTP korrigiert wird, kann das durchaus zu 'Zeitsprüngen' bzw. Differenzen zwischen zuletzt geschriebenem Timestamp und aktueller Zeit führen. Wenn dann der Timeout zu knapp konfiguriert ist....

>Und ... das könnte Sie treffen... einmal wöchentlich (mehr schaffen wir mengenmäßig nicht) werden die VMs per TSM4VE für Desaster Recovery gesichert. Das erfolgt, so weit ich das in VMware erkennen kann, in der Nacht von Sonntag auf Montag. Dazu wird ein Snapshot der VM angelegt und per Change Block Tracking incrementell gesichert. Danach wird der Snapshot wieder aufgelöst. Es ist durchaus möglich, das VMs bzw. einzelne Anwendungen dann verzögert reagieren. Je nach Menge der Änderungen auf den Disks einer VM kann das Auflösen des Snapshots mehrere Minuten dauern. Ein Snapshot bei VMware ist quasi ein Transaktionslog, in das die Änderungen der Platte zwischengespeichert werden, während die eigentliche Disk eingefroren ist. Dieses Log wird dann incrementell in die Disk überführt. In der Endphase kann es dann zu Hängern im Bereich von mehreren Sekunden kommen.

>Wir hatten früher (vor VMware) das Mailsystem in einem HA-Cluster in Betrieb. Da waren die Timeouts eher im Bereich von 30 bis 60 Sekunden angesiedelt. Mit Retry-Option um der Anwendung eine Chance zu geben auch zu erkennen, ob der gerade blockierte Host sich wieder erholt hat. Bei kürzeren Timeouts haben die Cluster Member sich zu häufig gegenseitig abgeschossen. 
