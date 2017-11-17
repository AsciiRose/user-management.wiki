## Benutzerverwaltung

Die Standardbenutzerverwaltung unter UNIX-artigen Betriebssystemen hat ein dateibasiertes Backend, welches Sie im Folgenden kennen lernen werden. Grundsätzlich gibt es die Möglichkeit, mitels Pluggable Authentication Modules (PAM) praktisch jedes beliebige Backend zu nutzen (z.B. LDAP). In der Praxis geschieht jenes vor allem, wenn die selbe Benutzerverwaltung von mehreren Maschinen genutzt werden soll.

### Die dateibasierte Variante besteht im Wesentlichen aus folgenden Dateien:

     /etc/passwd
     /etc/shadow
     /etc/group
     /etc/gshadow

Einzelheiten zum Aufbau der Dateien finden Sie in den entsprechenden Manpages des Bereichs 5.

### Zur Benutzerverwaltung stehen u.a. folgende Befehle/Hilfsprogramme zur Verfügung:

     passwd (unterschiedliches Verhalten je nach Benutzertyp unter dem es ausgeführt wird)
     useradd, userdel, usermod
     groupadd, groupdel, groupmod
     chpasswd
