# **Befehle**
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

     if test $foo -ne 23 ; then    #Prüft, ob in $foo ein Wert ungleich 23 steht

Dies kann man auch kompakter schreiben

     if [ $foo -ne 23 ]; then

## **Ganzzahlvergleiche**
     -lt Überprüft ob Zahl kleiner ist
     -gt Überprüft ob Zahl größer ist
     -eq Überprüft ob Zahl gleich ist
     -ne Überprüft ob Zahl ungleich ist

### Beispiel: 
    if [ $# -lt 4 ]    #Prüft ob Anzahl der Parameter kleiner als 4 ist
    if [ $# -gt 4 ]    #Prüft ob Anzahl der Parameter größer als 4 ist
    if [ $? -eq 0 ]    #Prüft ob der letzte Exit-Code 0 ist
    if [ $? -ne 0 ]    #Prüft ob der letzte Exit-Code ungleich 0 ist

## **Bedingungen für Zeichenfolgen**
     -z Länge der Zeichenfolge ist Null
     -n Länge der Zeichenfolge ist ungleich Null

### Beispiel: 
    if [ -z $1 ]    #Ist wahr, wenn die Länge der Zeichenkette Null ist
    if [ -n $1 ]    #Ist wahr, wenn die Länge der Zeichenkette ungleich Null ist

## **Dateitests**
     -w Überprüft ob Datei existiert und beschreibbar ist
     -p Überprüft ob Datei Existiert und eine Named Pipe ist
     -d Überprüft ob Datei existiert und ein Verzeichnis ist

### Beispiel: 
    if [ -w TESTDatei ]          #Ist wahr, wenn die Datei TESTDatei existiert und beschreibbar ist
    if [ -p TESTDatei ]          #Ist wahr, wenn die Datei TESTDatei existiert und eine Named Pipe ist
    if [ -d TESTVerzeichnis ]    #Ist wahr, wenn das Verzeichnis TESTVerzeichnis existiert