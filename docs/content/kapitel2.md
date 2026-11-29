# Kapitel 2 – Vom Pseudocode zum ersten Programm

{{ fortschritt(2) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Abläufe in **sprachneutralem Pseudocode** beschreiben – zur Planung, zur Verständigung und als Grundlage für **Testfälle**
- Aus Pseudocode Schritt für Schritt **gut lesbaren C#-Code** ableiten
- **Visual Studio** einrichten, ein Konsolenprojekt anlegen, erstellen (**Build**) und starten (**Run**)
- Mit `Console.Write`, `Console.WriteLine` und `Console.ReadLine` Texte **aus- und eingeben**
</div>

---

## So gehst du vor

1. Lies die Abschnitte und klappe die interaktiven Bausteine auf, um das Gelesene direkt auszuprobieren.
2. Lege das erste Projekt in Visual Studio **wirklich mit an** – nur lesen reicht hier nicht.
3. Bearbeite die **Kurzübungen**. Im **Praxis-Teil** arbeitest du danach mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Du erklärst einer Kollegin im Call, wie sie die Fläche eines Zimmers berechnet – ohne Fachbegriffe, Schritt für Schritt.
    **Schreib deine Schritte in den Chat.** Wir vergleichen: Welche Reihenfolge? Was muss sie vorher wissen?

---

## 2.1 Pseudocode und das EVA-Prinzip

**Pseudocode** beschreibt einen Ablauf in einer Mischung aus Alltagssprache und festen Schlüsselwörtern. Er ist **sprachneutral** – derselbe Pseudocode lässt sich in C#, Python oder Java umsetzen. Du kennst ihn aus M3.2; hier dient er als Bauplan für echten Code und erfüllt drei Zwecke:

- **Planung:** Du löst zuerst das Problem und kümmerst dich erst danach um Semikolons und Klammern.
- **Verständigung:** Auch Personen ohne C#-Kenntnisse können den Ablauf lesen und prüfen.
- **Testfälle:** Aus jedem Schritt und jeder Bedingung ergibt sich, was später getestet werden muss.

Guter Pseudocode hat **eine Anweisung pro Zeile**, **großgeschriebene Schlüsselwörter** (`EINGABE`, `AUSGABE`, `WENN … DANN … SONST`), Zuweisungen mit Pfeil (`←`), **sprechende Namen** – und **keine** sprachspezifischen Details wie `int`, `;` oder `Console.WriteLine`.

=== "Pseudocode"

    ```text
    EINGABE bestellwert
    WENN bestellwert >= 100 DANN
        rabatt ← 10
    SONST
        rabatt ← 0
    ENDE WENN
    AUSGABE rabatt
    ```

=== "Struktogramm"

    <div class="nsd">
      <div class="nsd-action">Eingabe: bestellwert</div>
      <div class="nsd-condition">bestellwert &gt;= 100 ?</div>
      <div class="nsd-branches">
        <div class="nsd-branch"><div class="nsd-branch-label">Ja</div><div class="nsd-branch-body">rabatt ← 10</div></div>
        <div class="nsd-branch"><div class="nsd-branch-label">Nein</div><div class="nsd-branch-body">rabatt ← 0</div></div>
      </div>
      <div class="nsd-action">Ausgabe: rabatt</div>
    </div>

Fast jedes Programm folgt dabei dem **EVA-Prinzip**: **E**ingabe (Welche Daten kommen hinein?) → **V**erarbeitung (Was passiert damit?) → **A**usgabe (Was wird sichtbar?). Wenn du diese drei Fragen nicht in je einem Satz beantworten kannst, ist die Aufgabe noch nicht klar genug.

{{ widget("k2", "eva") }}

---

## 2.2 Vom Pseudocode zu C# – und zu Testfällen

Wir planen ein Programm, das Länge und Breite eines Rechtecks abfragt und die Fläche ausgibt. Jede Pseudocode-Zeile wird zu **einer** C#-Zeile; Namen und Reihenfolge bleiben erhalten. So kann jeder beide Fassungen nebeneinanderlegen und vergleichen.

=== "Pseudocode"

    ```text
    AUSGABE "Länge in cm: "
    EINGABE laenge
    AUSGABE "Breite in cm: "
    EINGABE breite
    flaeche ← laenge * breite
    AUSGABE "Fläche: ", flaeche, " cm²"
    ```

=== "C#"

    ```csharp
    Console.Write("Länge in cm: ");
    int laenge = int.Parse(Console.ReadLine());
    Console.Write("Breite in cm: ");
    int breite = int.Parse(Console.ReadLine());
    int flaeche = laenge * breite;
    Console.WriteLine("Fläche: " + flaeche + " cm²");
    ```

=== "Testfälle"

    | Nr. | Länge | Breite | Erwartete Ausgabe | Warum dieser Test? |
    |---|---|---|---|---|
    | 1 | 400 | 300 | `Fläche: 120000 cm²` | Normalfall |
    | 2 | 1 | 1 | `Fläche: 1 cm²` | kleinster sinnvoller Wert |
    | 3 | 0 | 250 | `Fläche: 0 cm²` | Grenzfall: eine Seite ist 0 |
    | 4 | abc | – | *im Pseudocode nicht geregelt* | Fehleingabe |

Neu in C# sind nur Details: ein **Datentyp** (`int` für ganze Zahlen), `=` statt Pfeil, Klammern und das **Semikolon** am Zeilenende. Gerechnet wird in beiden Fassungen mit `+`, `-`, `*` (mal) und `/` (geteilt); es gilt Punkt vor Strich, und runde Klammern wirken wie in der Mathematik: `2 * (laenge + breite)`. Die Testfälle entstehen schon **vor** dem Programmieren: typische Eingaben, Grenzfälle, Fehleingaben. Testfall 4 zeigt den Wert des Vorgehens – der Pseudocode regelt nicht, was bei Text statt Zahl passiert. Solche Lücken findest du auf dem Papier, nicht erst beim Kunden.

{{ widget("k2", "pseudo_zu_csharp") }}

---

## 2.3 Visual Studio: Projekt anlegen, Build und Run

**Visual Studio** ist die Entwicklungsumgebung (*IDE*) von Microsoft: Editor, Compiler und Debugger in einem. Installiere die kostenlose **Community Edition** (2022 oder neuer) und wähle im Installer die Workload **„.NET-Desktopentwicklung"**. Auf macOS und Linux nutzt du stattdessen Visual Studio Code mit dem *C# Dev Kit* und legst das Projekt mit `dotnet new console --use-program-main` an.

!!! live "Live-Coding"
    Ich teile meinen Bildschirm – klicke jeden Schritt direkt mit:

    1. Visual Studio starten → **„Neues Projekt erstellen"**
    2. Vorlage **„Konsolen-App"** mit dem Etikett **C#** wählen (nicht „.NET Framework")
    3. Projektname `ErstesProgramm`, Framework **.NET 8** oder neuer
    4. Häkchen bei **„Keine Anweisungen der obersten Ebene verwenden"** setzen → *Erstellen*
    5. Mit ++ctrl+f5++ starten – in der Konsole erscheint `Hello, World!`

Durch das Häkchen zeigt Visual Studio in `Program.cs` das vollständige Grundgerüst mit `namespace`, `class` und `Main` – die Details klären wir in Kapitel 3. Für heute gilt: **Dein Code steht zwischen den geschweiften Klammern von `Main`**, dort, wo jetzt `Console.WriteLine("Hello, World!");` steht.

Der Code muss übersetzt werden, bevor er läuft: ++ctrl+shift+b++ **erstellt** nur (Build), ++f5++ erstellt und startet **mit** Debugger, ++ctrl+f5++ erstellt und startet **ohne** Debugger. Schlägt der Build fehl, steht in der **Fehlerliste** am unteren Rand, in welcher Zeile das Problem liegt. Eine **rote** Wellenlinie im Code markiert einen Fehler, eine **grüne** nur eine Warnung.

---

## 2.4 Ausgaben in der Konsole

Die **Konsole** ist das Textfenster, in dem unser Programm läuft. `Console.WriteLine("Text");` gibt Text aus und springt **in die nächste Zeile**. `Console.Write("Text");` bleibt **in derselben Zeile** – praktisch für eine Frage, hinter der direkt getippt werden soll. `Console.WriteLine();` ganz ohne Text gibt eine **Leerzeile** aus.

Variablen baust du am lesbarsten per **String-Interpolation** in eine Ausgabe ein: Vor dem Anführungszeichen steht ein `$`, und alles in geschweiften Klammern wird durch den Wert der Variable ersetzt.

```csharp
string name = "Mia";
int alter = 31;
Console.WriteLine($"Hallo {name}, du bist {alter} Jahre alt.");
```

Ohne das `$` würde `{name}` wörtlich ausgegeben. Die ältere Alternative ist die **Verkettung** mit `+`: `"Hallo " + name + ", du bist " + alter + " Jahre alt."` – gleiche Ausgabe, aber schwerer zu lesen.

{{ widget("k2", "write_writeline") }}

---

## 2.5 Eingaben von der Tastatur

`Console.ReadLine()` hält das Programm an, bis der Benutzer etwas tippt und ++enter++ drückt. Das Ergebnis ist **immer Text** (`string`) – auch wenn `42` getippt wurde. Einen Text speicherst du direkt in einer `string`-Variable; zum Rechnen wandelst du ihn mit `int.Parse(…)` in eine ganze Zahl um:

```csharp
Console.Write("Wie heißt du? ");
string name = Console.ReadLine();
Console.Write("Wie alt bist du? ");
int alter = int.Parse(Console.ReadLine());
Console.WriteLine($"{name}, nächstes Jahr bist du {alter + 1}.");
```

!!! warning "Grüne Wellenlinie unter ReadLine"
    Visual Studio unterstreicht `Console.ReadLine()` hier grün. Das ist eine **Warnung**, kein Fehler – dein Programm läuft. Tippt jemand bei `int.Parse` etwas wie `abc` ein, bricht das Programm ab; in der Konsole steht dann eine Meldung mit `System.FormatException`. Was hinter beidem steckt und wie du den Abbruch verhinderst, klären wir in **Kapitel 5**.

{{ widget("k2", "eingabe_trace") }}

---

## Kurzübungen

{{ task(file="tasks/k2_01.yaml") }}

{{ task(file="tasks/k2_02.yaml") }}

{{ task(file="tasks/k2_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k2") }}

---

## Kapitel-Quiz

{{ widget("k2", "abschlussquiz") }}
