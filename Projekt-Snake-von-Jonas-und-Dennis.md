# Grading Criteria Programmieren T3INF1004
In jedem Unterbereich werden die Punkte (gerne auch Links ins GIT) erklärt, wie das LO erreicht worden ist.
Alle Kriterien betreffen nur die Projektarbeit. Beweismaterial kommt aus dem Gruppenprojekt.

## FACHKOMPETENZ (40 Punkte)

# Die Studierenden kennen die Grundelemente der prozeduralen Programmierung. (10)
# - Algorithmenbeschreibung und Datentypen

Als Beispiel findet man in unserem Code einen Algorithmus von Zeile 188 bis 198. Dieser Algorithmus sorgt dafür, dass Früchte random auf dem Spielfeld gespawnt werden. Außerdem findet man in den Zeilen 221 bis 232 einen weiteren Algorithmus, der die Hindernisse aus Level 2 zeichnet. 


# - E/A-Operationen und Dateiverarbeitung

Bei E/A Operationen haben wir unter anderem die Steuerung der Schlange mit Hilfe der Pfeiltasten oder WASD (siehe Zeilen 428 bis 448). In der Funktion "def Schlange_bewegen" (Zeile 63 bis 73) findet die Datenverarbeitung statt, da sich hier die Schlange durch die Werte für die Richtung bewegt welche durch die Pfeiltasten eingegeben werden. 

Die Datei mit den gespeicherten Daten wird in "def laden()" (Zeilen 548 bis 568) in das Programm geladen In den Zeilen 1037 bis 1040 werden die Sternenlevel in die Datei gespeichert


# - Operatoren

In Zeile 280 sieht man eine Abfolge von "OR"-Operatoren. Die Zeile sorgt dafür, dass die Frucht nicht direkt neben einem Hindernis spawnt bzw. das jede Frucht erreichbar ist, z.B. wenn 2 Kakteen an einer Wandhälfte sind und die Frucht dazwischen liegt.

In Zeile 286 stehen viele "<=", "<", "OR"- und "NOT"-Operatoren. Diese sorgen dafür, dass die Schlange nicht aus dem Feld rausfahren kann.


# - Kontrollstrukturen

In unserem Code haben wir viele If-Funktionen verwendet. Ein Beispiel findet man in Zeile 400, dass wenn man sich in Level 1 oder Level 2 befindet, die Schriftfarbe des Highscores dunkelgrün ist.

In Zeile 401 befindet sich ein "else", dass die Schriftfarbe weiß färbt, wenn man sich in Level 3 befindet.

Eine for-Schleife findet man z.B. in Zeile 214, die jedes Hindernis auf den Bildschirm malt

Außerdem findet man im Code while-Schleifen, wie z.B. in den Zeilen 188 bis 198, die solange läuft bis für die Frucht eine Position gefunden wurde, die nicht in der Hindernisliste enthalten ist.


# - Funktionen

In Zeile 413 befindet sich beispielsweise die Funktion "def play()", welche dafür sorgt, dass das eigentliche Gameplay stattfinden kann. Die Funktion wird aufgerufen sobald man im Main Menü auf den Play-Button, oder nach dem Tod auf den Restart-Button drückt.


# - Stringverarbeitung

Die Funktion "def unlock_screen()" (ab Zeile 628) zeigt z.B. die Ausgabe von Text/Sätzen, welche mit Hilfe von String-Eingaben ermöglicht wird. Außerdem werden Strings in den Zeilen 123 bis 143 in der Funktion "def update_Kopf_Grafiken()" verwendet um festzustellen, welcher Skin gerade ausgewählt ist und dementsprechend den Kopf richtig darzustellen. 


# - Strukturierte Datentypen

In der "class Schlange" in den Zeilen 13 bis 175 wird die Schlange erstellt und ihre grundlegenden Funktionen erzeugt.

In Zeile 15 befindet sich ein Beispiel für eine Liste, die die Startwerte bzw. den Körper der Schlange beinhaltet.

# Sie können die Syntax und Semantik von Python (10)

Wir sind besonders auf unseren Levelscreen und auf die Freischaltung von Level 3 stolz, da man zunächst denkt, dass man durch die Erreichung von 3 Sternen bei den ersten 2 Leveln denkt, dass man das Spiel erfolgreich absolviert hat, aber dann doch noch eine Warnung kommt, dass man sich noch auf ein drittes Abenteuer gefasst machen kann, dass noch schwieriger ist, als die anderen davor. 
Besonders der Aufbau des Codes ist in diesem Fall sehr strukturiert und gut lesbar. Natürlich spielt hier auch die Syntax eine wichtige Rolle, da der Code sonst nicht funktionieren würde oder es im Spiel selbst zu einigen Problemen kommen könnte.

Den Code findet man in den Zeilen 891 bis 972.


# Sie können ein größeres Programm selbständig entwerfen, programmieren und auf Funktionsfähigkeit testen (Das Projekt im Team) (10)

Jonas:
- class Frucht
- def Kollisionen
- def Gras_Feld
- def play_upside_down
- def laden
- def unlock_screen
- def ton_aendern
- def reset_highscore (reset button)
- def unlock3
- class hindernisse
- def restart

Dennis:
- class Schlange
- def check_fail und def Tod
- def play
- def main_menu
- def options
- def skins
- def level
- def sterne
- Sprites und Hintergründe ausgesucht


# Sie kennen verschiedene Datenstrukturen und können diese exemplarisch anwenden. (10)

Wir haben hauptsächlich auch als zusammengesetzte Datenstrukturen Listen mit Vektoren verwendet. Ein Beispiel hierfür findet man in "def random_hindernisse()" (Ab Zeile 221). In dieser Funktion werden die Hindernisse random auf dem Spielfeld gespawnt, falls diese in der Schlange oder Frucht liegen werden sie erneut randomized. Danach wird der finale Wert der Liste zugeordnet, welche später auf den Bildschirm gezeichnet wird.

Außerdem haben wir primitive Datenstrukturen in Form von Strings, Integers, booleans verwendet. Die Funktion "def unlock_screen()" (ab Zeile 628) zeigt z.B. die Ausgabe von Text/Sätzen.

Integers haben wir fast überall in unserem Code verwendet. Diese sorgen dafür, dass man Objekte auf die richtige Position platzieren kann.

Booleans haben wir in ist_ton_an (z.B. in "def ton_aendern()" in Zeile 737) um festzustellen ob der Ton an- oder ausgeschaltet ist.


## METHODENKOMPETENZ (10 Punkte)

# Die Studierenden können eine Entwicklungsumgebung verwenden um Programme zu erstellen (10)

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/52385613-0583-49b9-a7d5-ebf18820a8d4)

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/37d880d9-6a82-42d5-aa4c-f9d14f0d56f6)

Wir haben hauptsächlich zusammen über Visual Studio Code mit Hilfe einer Live Share Extension gearbeitet, sodass jeder seinen zugewiesenen Part coden konnte. Wenn wir damit fertig waren haben wir immer unseren jeweiligen verfassten Code commited.


## PERSONALE UND SOZIALE KOMPETENZ (20 Punkte)

# Die Studierenden können ihre Software erläutern und begründen. (5)
<!-- Jeder in der Gruppe: You have helped someone else and taught something to a fellow student (get a support message from one person) -->

# Sie können existierenden Code analysieren und beurteilen. (5)
<!-- Pro Gruppe:You have critiqued another group project. Link to your critique here (another wiki page on your git) and link the project in the critique, use these evaluation criteria to critique the other project. Make sure they get a top grade after making the suggested changes -->

# Sie können sich selbstständig in Entwicklungsumgebungen und Technologien einarbeiten und diese zur Programmierung und Fehlerbehebung einsetzen. (10)
<!-- Which technology did you learn outside of the teacher given input -->
<!-- Did you or your group get help from someone in the classroom (get a support message here from the person who helped you) -->



## ÜBERGREIFENDE HANDLUNGSKOMPETENZ (30 Punkte)

# Die Studierenden können eigenständig Problemstellungen der Praxis analysieren und zu deren Lösung Programme entwerfen (30)

Zu Beginn hatten wir starke Probleme bei der Erstellung von Level 2, da hier Kakteen als Hindernisse hinzukamen und man stirbt, wenn man diese berührt. Das Schwierige daran war, dass die Kakteen immer wieder an der gleichen Position wie die Frucht gespawnt sind. Wir waren an dieser Stelle sehr verzweifelt, weil wir ja eigentlich definiert haben, dass die Kakteen nicht an der selben Stelle wie die Frucht platziert werden darf. Unsere Lösung war dann, dass wir eine Fruchtliste erstellt haben, dann haben wir beim Start 2 Früchte generieren lassen, diese der Liste angehängt und immer beim Spawn einer Frucht die Frucht mit dem Index -2 spawnen lassen. Während die für den Index -1 immer gilt, dass diese nicht in den Kakteen spawnen kann.

Der oben beschriebene Code befindet sich in den Zeilen 178 (class frucht) bis 232 (class hindernisse) und in Zeile 280.

Bei der Implementation hatten wir ab und zu Klammern vergessen oder "=" statt "==". Bei Einfügen von Dateien wurde auch manchmal das falsche Format geschrieben. Funktionen wurden manchmal nicht aufgerufen und man wunderte sich warum das Programm nicht funktionierte :-)

Vom Zeit- bzw. Teammanagement hat alles gut funktioniert, jeder wusste was er zu tun hatte und es gab nie irgendwelche Streitigkeiten. Somit kamen wir recht zügig voran und konnten das Projekt fristgerecht beenden.

Bei den Funktionalitäten klappt auch alles gut bzw. alles funktioniert so, wie es funktionieren sollte.


## Kenntnisse in prozeduraler Programmierung:

# - Algorithmenbeschreibung

# - Datentypen

# - E/A-Operationen und Dateiverarbeitung

# - Operatoren

# - Kontrollstrukturen

# - Funktionen

# - Stringverarbeitung

# - Strukturierte Datentypen
