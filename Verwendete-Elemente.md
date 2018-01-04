## **Befehle**
     $#     Liefert Anzahl der Parameter
     $?     Liefert den letzten Exit-Code
     chown  Ändert Eigentum-Besitzer und Eigentum-Gruppe
     chmod  Ändert die Zugriffsrechte
     cat    Anzeigen von Dateiinhalten
     cut    Spricht spaltenweise Abschnitte in Textdateien an
     export Exportiert die Variable
     return Liefert zurück
     exit   Bricht ab
     touch  Erstellt leere Datei
     mkdir  Legt Verzeichnis an
     sort   Dateien Zeilenweise sortieren / Überprüfen ob Dateien sortiert sind
     grep   Durchsucht Dateien nach Textstücken
     wc     Zählt Wörter, Zeichen und Bytes in Textdateien
     let    Ermöglicht mit Variablen mathematisch zu operieren

# Tests

Für Tests benutzen wir die bash-Funktion "Test". Diese kann folgendermassen aufgerufen werden: 

`if test $foo -ne 23 ; then # Prüft, ob in $foo ein Wert ungleich 23 steht`

Dies kann man auch kompakter schreiben

`if [ $foo -ne 23 ]; then`

## **Ganzzahlvergleiche**
     -lt Überprüft ob Zahl kleiner ist
     -eq Überprüft ob Zahl gleich ist
     -gt Überprüft ob Zahl größer ist
     -ne Überprüft ob Zahl ungleich ist

### Beispiel: 

`if [ ] ... `

## **Bedingungen für Zeichenfolgen**
     -z Länge der Zeichenfolge ist Null
     -n Länge der Zeichenfolge ist ungleich Null

## **Dateitests**
     -d Überprüft ob Datei existiert und ein Verzeichnis ist
     -w Überprüft ob Datei existiert und beschreibbar ist
     -p Überprüft ob Datei Existiert und eine Named Pipe ist
