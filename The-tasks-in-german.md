### **Aufgabe 1:**

Um die Funktionsweise der Benutzerverwaltung kennen zu lernen, ist Ihre erste Aufgabe, einen "normalen" Benutzer (ähnlich dem Benutzer pi) anzulegen, ohne die o.g. Befehle (außer passwd) zu nutzen. Editieren Sie hierzu die entsprechenden Dateien und führen Sie ggf. weitere Schritte durch.

_Der Benutzer soll folgende Eigenschaften haben:_

    Benutzername: piuser
    Passwort: geheim
    primäre Gruppe: users (ggf. vorher anlegen)
    weitere Gruppen: www-data, audio
    Heimatverzeichnis: /home/piuser
    Loginshell: /bin/bash

Erstellen Sie ein elektronisches Dokument, in dem Sie jeden Schritt zusammen mit einer kurzen Erläuterung festhalten.

### **Aufgabe 2:**

Obwohl UNIX-artige Betriebssysteme nur zwei Arten von Benutzern unterscheiden - root und normale Benutzer - werden in der Literatur manchmal sogenannte Systembenutzer als weitere Nutzerart beschrieben. Auf Ihrem RaspberryPi fällt in diese Kategorie beispielsweise der Benutzer sshd.

Arbeiten Sie die von "normalen" Benutzern, wie z.B. pi abweichenden Eigenschaften dieser sogenannten Systembenutzer heraus und begründen Sie diese kurz.

### **Aufgabe 3:**

Erstellen Sie ein Skript, das automatisiert Benutzer anlegt und außerdem folgende Eigenschaften hat:

    * Als Aufrufparameter können beleibig viele Benutzernamen angegeben werden.
    * Die primäre Gruppe und die Loginshell werden per Variable konfiguriert.
    * Das den Heimatverzeichnissen übergeordnete Verzeichnis wird per Variable konfiguriert.
    * Die Namen der Heimatverzeichnisse entsprechen den Benutzernamen.
    * Passwörter werden automatisch generiert (pwgen, ggf. installieren).
    * Eine CSV-Datei mit Benutzernamen und den vergebenen Passwörtern wird erzeugt.
