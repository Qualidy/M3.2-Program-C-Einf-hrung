# Kapitel 8 – Schleifen

{{ fortschritt(8) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wiederholte Abläufe mit **`while`**, **`do-while`**, **`for`** und **`foreach`** programmieren
- Schleifen mit **`break`** vorzeitig beenden und mit **`continue`** einen Durchlauf überspringen
- Entscheiden, **welche Schleife** zu welcher Aufgabe passt, und typische Fehler vermeiden
</div>

---

## So gehst du vor

1. Lies die Abschnitte und klappe die interaktiven Bausteine auf, um das Gelesene direkt auszuprobieren.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Die Zahlen von 1 bis 5 gibst du mit fünf `Console.WriteLine` aus. **Und wenn es 5.000 sein sollen – oder so viele, wie der Benutzer eingibt?**
    Schreib in den Chat: Wo begegnet dir im Alltag das Muster „Wiederhole, bis …" oder „Für jedes … tue …"?

---

## 8.1 `while` und `do-while`

Eine **Schleife** wiederholt einen Block von Anweisungen, **solange** eine Bedingung wahr ist. Bei `while` steht die Bedingung am Anfang (**kopfgesteuert**): Ist sie sofort falsch, läuft der Rumpf kein einziges Mal. Bei `do-while` steht sie am Ende (**fußgesteuert**): Der Rumpf läuft **mindestens einmal** – ideal für Eingaben, denn du musst erst fragen, bevor du prüfen kannst.

=== "while"

    ```csharp
    int zahl = 3;
    while (zahl > 0)            // Prüfung VOR jedem Durchlauf
    {
        Console.WriteLine(zahl);
        zahl--;                 // ohne diese Zeile: Endlosschleife!
    }
    Console.WriteLine("Start!");
    ```

=== "do-while: Eingabe absichern"

    ```csharp
    int alter;
    bool gueltig;
    do
    {
        Console.Write("Wie alt bist du? ");
        gueltig = int.TryParse(Console.ReadLine(), out alter);
        if (!gueltig)
        {
            Console.WriteLine("Das war keine ganze Zahl.");
        }
    } while (!gueltig);         // Achtung: hier steht ein Semikolon
    ```

Jede Schleife braucht drei Dinge: einen **Startwert**, eine **Bedingung** und eine **Veränderung**, die die Bedingung irgendwann falsch macht.

Im `do-while`-Beispiel sind `alter` und `gueltig` **vor** dem `do` deklariert: Die Bedingung hinter `while` steht außerhalb des Blocks und kennt nur Variablen von dort. Soll die Zahl zusätzlich in einem Bereich liegen, hängst du die Prüfung mit `&&` an: `gueltig = int.TryParse(Console.ReadLine(), out alter) && alter >= 0 && alter <= 120;`

!!! live "Live-Coding"
    1. Start mit `int.Parse(Console.ReadLine())` – mit der Eingabe `abc` zum Absturz bringen.
    2. Auf `int.TryParse` umstellen und `do-while` darum legen.
    3. Erweitern: Die Zahl muss zusätzlich zwischen 0 und 120 liegen.

{{ widget("k8", "while_trace") }}

---

## 8.2 Die `for`-Schleife

Wenn du **vorher weißt, wie oft** wiederholt wird, ist `for` die erste Wahl. Startwert, Bedingung und Veränderung stehen in **einer** Zeile, getrennt durch Semikolons: `for (int i = 1; i <= 5; i++) { ... }`

| Teil | Im Beispiel | Wann wird er ausgeführt? |
|---|---|---|
| **Initialisierung** | `int i = 1` | **einmal**, ganz am Anfang |
| **Bedingung** | `i <= 5` | **vor jedem** Durchlauf – bei `false` ist Schluss |
| **Schritt** | `i++` | **nach jedem** Durchlauf |

Die Zählvariable heißt traditionell `i` und existiert nur innerhalb der Schleife. Schleifen lassen sich auch **verschachteln**: Steht eine Schleife im Rumpf einer anderen, läuft die innere bei **jedem** Durchlauf der äußeren komplett durch – bei 3 äußeren und 4 inneren Durchläufen also 12-mal. Die beiden Zählvariablen brauchen dann verschiedene Namen (z. B. `zeile` und `spalte`).

Probiere im Labor aus:

1. `0`, `<`, `5`, Schritt `1`: Wie viele Durchläufe – und welchen Wert hat `i` danach?
2. Ändere nur die Bedingung auf `<=`. Was ändert sich?
3. Zähle rückwärts von 10 bis 1.
4. Was passiert bei Schrittweite `0`?

{{ lab("loop", "for-Schleife ausprobieren") }}

---

## 8.3 Die `foreach`-Schleife

Mit `foreach` besuchst du **jedes Element** eines Arrays genau einmal – ohne Zähler und Grenzen. Lies es wie einen Satz: „**Für jede** `zahl` **in** `zahlen` …". Das funktioniert auch mit den Zeichen (`char`) eines `string`.

=== "foreach"

    ```csharp
    int[] zahlen = { 4, 8, 15 };

    foreach (int zahl in zahlen)
    {
        Console.WriteLine(zahl);
    }
    ```

=== "for mit Index"

    ```csharp
    int[] zahlen = { 4, 8, 15 };

    for (int i = 0; i < zahlen.Length; i++)
    {
        Console.WriteLine("Position " + i + ": " + zahlen[i]);
    }
    ```

Brauchst du die **Position** oder willst du Elemente **ändern**, nimm `for` mit Index. Der Index beginnt bei **0** und endet bei `Length - 1`.

---

## 8.4 `break` und `continue`

`break` beendet die **gesamte Schleife** sofort. `continue` überspringt nur den **Rest des aktuellen Durchlaufs** und macht mit dem nächsten weiter.

```csharp
int[] werte = { 12, 7, -1, 30, 5 };

foreach (int wert in werte)
{
    if (wert < 0)
    {
        break;                  // negativer Wert: Schleife ganz abbrechen
    }
    if (wert < 10)
    {
        continue;               // kleine Werte überspringen
    }
    Console.WriteLine(wert);    // gibt nur 12 aus
}
```

!!! warning "Sparsam einsetzen"
    Viele `break` und `continue` machen eine Schleife schwer lesbar. Nutze sie dort, wo sie den Code **einfacher** machen – z. B. um eine Suche zu beenden, sobald etwas gefunden wurde.

{{ widget("k8", "break_continue_trace") }}

---

## 8.5 Welche Schleife wann – und typische Fehler

| Situation | Schleife |
|---|---|
| Anzahl der Durchläufe steht **vorher fest** („10-mal", „von 1 bis n") | `for` |
| **Jedes Element** eines Arrays oder jedes Zeichen eines Textes | `foreach` |
| Wiederholen, **solange** etwas gilt – eventuell auch gar nicht | `while` |
| **Mindestens einmal** ausführen, danach prüfen (Eingaben, Menüs) | `do-while` |

Drei Fehler passieren fast jedem: die **Endlosschleife** (Veränderung vergessen oder falsche Richtung – Abbruch mit ++ctrl+c++), der **Off-by-one-Fehler** (`<=` statt `<`: ein Durchlauf zu viel) und das **Semikolon nach dem Schleifenkopf** (`while (i < 5);` – der Block darunter gehört dann nicht mehr zur Schleife).

!!! info "Grenzfälle prüfen"
    Frage dich bei jeder Schleife: Was ist der **erste** Wert, was der **letzte**? Bei einem Array mit 3 Elementen sind die Indizes `0`, `1`, `2` – deshalb `i < zahlen.Length`.

{{ widget("k8", "schleifen_bughunt") }}

---

## Kurzübungen

{{ task(file="tasks/k8_01.yaml") }}

{{ task(file="tasks/k8_02.yaml") }}

{{ task(file="tasks/k8_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k8") }}

---

## Kapitel-Quiz

{{ widget("k8", "abschlussquiz") }}
