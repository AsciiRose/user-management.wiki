## Benutzerverwaltung

Die Standardbenutzerverwaltung unter UNIX-artigen Betriebssystemen hat ein dateibasiertes Backend, welches Sie im Folgenden kennen lernen werden. Grundsätzlich gibt es die Möglichkeit, mitels Pluggable Authentication Modules (PAM) praktisch jedes beliebige Backend zu nutzen (z.B. LDAP). In der Praxis geschieht jenes vor allem, wenn die selbe Benutzerverwaltung von mehreren Maschinen genutzt werden soll.

### Die dateibasierte Variante besteht im Wesentlichen aus folgenden Dateien:

_    /etc/passwd_
    _/etc/shadow_
    _/etc/group_
    _/etc/gshadow_

Einzelheiten zum Aufbau der Dateien finden Sie in den entsprechenden Manpages des Bereichs 5.

### Zur Benutzerverwaltung stehen u.a. folgende Befehle/Hilfsprogramme zur Verfügung:

_    * passwd (unterschiedliches Verhalten je nach Benutzertyp unter dem es ausgeführt wird)_
    _* useradd, userdel, usermod_
    _* groupadd, groupdel, groupmod_
    _* chpasswd_
