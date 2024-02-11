# Grading Criteria Programmieren T3INF1004
In jedem Unterbereich werden die Punkte (gerne auch Links ins GIT) erklärt, wie das LO erreicht worden ist.
Alle Kriterien betreffen nur die Projektarbeit. Beweismaterial kommt aus dem Gruppenprojekt.

## FACHKOMPETENZ (40 Punkte)

# Die Studierenden kennen die Grundelemente der prozeduralen Programmierung. (10)
![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/861ac845-ccab-417b-a0df-bdd69c68fefe)

Wir haben für unser Snake Game viel mit Funktionen und Klassen gearbeitet, sodass alles strukturiert und geordnet dargestellt werden kann. Als Beispiel findet man in unserem Code einen Algorithmus, der dafür sorgt, dass Früchte random auf dem Spielfeld gespawnt werden. 

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/9460369e-730e-4c1f-a0e6-83395a25b32f)

Für die Darstellung des Körpers der Schlange haben wir beispielsweise Vektoren benutzt, um die jeweiligen Bilder der Körperteile an die richtige Stelle des Körpers zu positionieren. Je nachdem in welche Richtung sich die Schlange bewegt, wird die Grafik der Körperteile angepasst.

Für die prozedurale Programmierung existieren außerdem einige Funktionen in unserem Code, die wiederum auf die main-Class zurückgreifen. Das hat den Vorteil, dass man nicht nochmal zusätzlich in die play-Loop Code reinschreiben muss und man dadurch Zeit und Speicherplatz spart.   


# Sie können die Syntax und Semantik von Python (10)
![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/cec64aad-44aa-4dfb-bf2d-096515b05f02)
![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/2e115d8e-5e8d-47cc-b1d9-b7f0e4ab130a)

Diese Funktion wird in unserem dritten Level aufgerufen. Sie sorgt dafür, dass sich die Tastenkombination der Steuerung alle 10 Sekunden ändert. Damit das funktioniert, muss für die Steuerung wieder auf die main-Class zugegriffen werden, weil sich die Schlange sonst nicht bewegen könnte. Daraufhin folgen die if-Sätze, die festlegen in welche Richtung sich die Schlange bei der jeweiligen Taste bewegen soll. Wenn man sich in Level 1 und 2 befindet, passiert zunächst nichts und die Steuerung bleibt in ihrem ursprünglichen Zustand, aber wenn man in Level 3 ist, wird das Bild jede Sekunde 60 mal geupdatet und um einen Countdown von 10 Sekunden zu erhalten muss man diesen dann auf 600 festlegen. Nach Ablauf der 10 Sekunden wird dann die Tastenkombination umgekehrt und verhalten sich nun Spiegelverkehrt zum ursprünglichen Zustand.


# Sie können ein größeres Programm selbständig entwerfen, programmieren und auf Funktionsfähigkeit testen (Das Projekt im Team) (10)
 Hier eine Auflistung, wer was programmiert hat:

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

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/b98b8a5d-682b-43df-b116-21ec60ef7eb0)

Wir haben hauptsächlich auch als zusammengesetzte Datenstrukturen Listen mit Vektoren verwendet. Ein Beispiel hierfür findet man in "def random_hindernisse()". In dieser Funktion werden die Hindernisse random auf dem Spielfeld gespawnt, falls diese in der Schlange oder Frucht liegen werden sie erneut randomized. Danach wird der finale Wert der Liste zugeordnet, welche später auf den Bildschirm gezeichnet wird.

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/9bddbeb3-417b-4217-b17a-282054aee40b)

Außerdem haben wir primitive Datenstrukturen in Form von Strings, Integers, booleans verwendet. Die Funktion "def unlock_screen()" zeigt z.B. die Ausgabe von Text/Sätzen.

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/646033b7-b982-4ded-8e42-50a3aed21c08)

Integers haben wir fast überall in unserem Code verwendet. Diese sorgen dafür, dass man Objekte auf die richtige Position platzieren kann.

![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/93c6cbad-f44b-4904-aeda-f24fe6c2e07f)
![image](https://github.com/TheGhodra/Code-Spaces-Jupyter/assets/152898751/96d5763c-dd50-477a-a1a7-2133150fb259)

Booleans haben wir in ist_ton_an (z.B. in "def ton_aendern()") um festzustellen ob der Ton an- oder ausgeschaltet ist.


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
