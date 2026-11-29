# Kapitel 3 – Grundgerüst und Syntax

{{ fortschritt(3) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Das **Grundgerüst** eines C#-Programms erläutern: Projekt und Assembly, `namespace`, `class`, `Main` und die Rolle von `using`-Direktiven
- **Groß-/Kleinschreibung**, **Semikolons** und **geschweifte Klammern** korrekt einsetzen
- Typische **Syntaxfehler** erkennen und mit der Fehlerliste **systematisch beheben**
- **Bezeichner**, **Schlüsselwörter**, **Literale** und **Kommentare** (`//`, `/* */`) richtig verwenden
</div>

---

## So gehst du vor

1. Lies die Abschnitte und klappe die interaktiven Bausteine auf, um das Gelesene direkt auszuprobieren.
2. Öffne parallel dein Projekt aus Kapitel 2 und **probiere die Beispiele aus** – auch die fehlerhaften.
3. Bearbeite die **Kurzübungen**. Im **Praxis-Teil** arbeitest du danach mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Um die eine Zeile `Console.WriteLine("Hello, World!");` herum hat Visual Studio etwa zehn weitere Zeilen erzeugt.
    **Schreib in den Chat:** Welches Wort darin kommt dir bekannt vor, welches wirkt völlig fremd – und wozu könnte es da sein?

---

## 3.1 Vom Projekt zum Grundgerüst

Beim Anlegen eines Projekts entstehen mehrere Dateien: Die **Projektmappe** (`.sln`, in neueren Versionen `.slnx`) fasst zusammengehörige Projekte zusammen. Das **Projekt** (`.csproj`) ist die Bauanleitung für ein Programm. Der **Quellcode** steht in `.cs`-Dateien wie `Program.cs`. Beim Build entsteht daraus die **Assembly** – eine `.dll`- bzw. `.exe`-Datei mit dem IL-Code im Ordner `bin`.

Der Quellcode selbst ist wie eine Matrjoschka aufgebaut:

```csharp
using System;

namespace ErstesProgramm
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hallo Welt!");
        }
    }
}
```

- **Zeile 1 – `using`-Direktive:** macht Namen aus dem Namensraum `System` direkt nutzbar (Abschnitt 3.2).
- **Zeile 3 – `namespace`:** ein „Nachname" für deinen Code, der Namenskonflikte verhindert.
- **Zeile 5 – `class Program`:** In C# steht jeder Code in einer Klasse.
- **Zeile 7 – `Main`:** der **Einstiegspunkt**. Hier beginnt das Programm – immer. `internal`, `static`, `void` und `string[] args` musst du vorerst nur wiedererkennen.
- **Zeile 9 – Anweisung:** Hier steht dein eigentlicher Code.
- **`{` und `}`** bilden **Blöcke** und zeigen, was wozu gehört.

!!! info "Und die Kurzform aus Kapitel 1?"
    Seit C# 9 darf man das Gerüst weglassen (**Top-Level-Statements**); der Compiler ergänzt es unsichtbar. Wir verwenden die klassische Form, weil sie zeigt, was wirklich passiert. Wo Beispiele das Gerüst aus Platzgründen weglassen, gilt: **Der Code steht in `Main`.**

{{ widget("k3", "grundgeruest_cloze") }}

---

## 3.2 using-Direktiven und Namensräume

Die .NET-Klassenbibliothek enthält Tausende Klassen. Damit sich Namen nicht in die Quere kommen, sind sie in **Namensräume** einsortiert – wie Dateien in Ordner. Die Klasse `Console` liegt im Namensraum `System`; ihr vollständiger Name lautet `System.Console`.

=== "Mit using"

    ```csharp
    using System;

    Console.WriteLine("Hallo");
    ```

=== "Ohne using – voll qualifiziert"

    ```csharp
    System.Console.WriteLine("Hallo");
    ```

Eine `using`-Direktive ist also nur eine **Abkürzung**: Sie sagt dem Compiler, in welchen Namensräumen er nach einem Namen suchen soll. Sie steht ganz oben in der Datei und lädt oder kopiert nichts. Neue Projekte binden `System` über **implizite usings** automatisch ein – deshalb fehlt die Zeile im Code, den Visual Studio erzeugt. In älteren Projekten und in Prüfungsaufgaben steht sie fast immer da.

---

## 3.3 Die wichtigsten Syntaxregeln

**Syntax** ist die Grammatik der Sprache. Der Compiler ist dabei unerbittlich: Ein falsches Zeichen genügt, und das Programm wird nicht erstellt.

| Regel | Richtig | Falsch |
|---|---|---|
| **Groß-/Kleinschreibung zählt** | `Console.WriteLine("Hi");` | `console.writeline("Hi");` |
| **Jede Anweisung endet mit `;`** | `int alter = 30;` | `int alter = 30` |
| **Blöcke stehen in `{ }`**, jede Klammer wird geschlossen | `{ … }` | `{ …` |
| **Kein `;` nach einem Blockkopf** | `class Program` | `class Program;` |
| **Text steht in doppelten Anführungszeichen** | `"Hallo"` | `'Hallo'` |

Leerzeichen, Zeilenumbrüche und **Einrückungen** sind dem Compiler dagegen egal – sie sind **für Menschen** da. Halte dich an die Regel: nach jeder `{` eine Stufe einrücken, vor der `}` wieder zurück. Visual Studio räumt mit ++ctrl+k++ gefolgt von ++ctrl+d++ das ganze Dokument für dich auf.

{{ widget("k3", "syntax_bughunt") }}

---

## 3.4 Fehler systematisch beheben

Es gibt drei Fehlerarten: **Compilerfehler** fallen beim Build auf, das Programm startet gar nicht. **Laufzeitfehler** lassen das laufende Programm abstürzen, etwa wenn `int.Parse` die Eingabe `abc` bekommt. **Logikfehler** meldet niemand – das Programm läuft, rechnet aber falsch. Sie findest du nur durch Testen.

Bei Compilerfehlern hilft die **Fehlerliste** (falls nicht sichtbar: Menü *Ansicht → Fehlerliste*): Sie nennt Code, Beschreibung, Datei und Zeile. Einträge mit gelbem Dreieck sind nur **Warnungen** – sie verhindern den Build nicht und dürfen vorerst stehen bleiben. Die häufigsten Fehlercodes:

| Code | Meldung (sinngemäß) | Typische Ursache |
|---|---|---|
| `CS1002` | `; erwartet` | Semikolon vergessen |
| `CS1513` | `} erwartet` | Schließende Klammer fehlt |
| `CS0103` | Der Name „x" ist im aktuellen Kontext nicht vorhanden | Tippfehler, Groß-/Kleinschreibung, Variable nie deklariert |
| `CS1061`, `CS0117` | „Typ" enthält keine Definition für „x" | Tippfehler hinter dem Punkt, z. B. `name.Lenght` oder `Console.Writeline` |
| `CS0029` | Typ „string" kann nicht implizit in „int" konvertiert werden | Text in eine Zahl-Variable geschrieben |
| `CS0165` | Verwendung der nicht zugewiesenen lokalen Variablen „x" | Variable ohne Wert benutzt |
| `CS1012` | Zu viele Zeichen im Zeichenliteral | Text in einfachen statt doppelten Anführungszeichen |
| `CS5001` | Das Programm enthält keine als Einstiegspunkt geeignete „Main"-Methode | `Main` falsch geschrieben, z. B. `main` – die Meldung hat **keine** Zeilenangabe |

**Vorgehen:**

1. **Den obersten Fehler zuerst** – ein einziger Fehler erzeugt oft viele Folgefehler.
2. Meldung **vollständig lesen**, per Doppelklick zur Stelle springen.
3. Steht dort nichts Auffälliges, **eine Zeile darüber** schauen: Ein fehlendes Semikolon bemerkt der Compiler oft erst in der Folgezeile.
4. **Genau einen Fehler beheben**, neu erstellen (++ctrl+shift+b++), wiederholen.
5. Ist die Liste leer: **testen**, ob das Programm auch das Richtige tut.

!!! live "Live-Coding"
    Ich teile meinen Bildschirm, ihr sagt im Chat voraus, was der Compiler meldet:

    1. Semikolon löschen → Build → Welcher Code, welche Zeile?
    2. `Console` kleinschreiben → Build → Meldung vergleichen
    3. Die letzte `}` löschen → Wo meldet der Compiler den Fehler?
    4. Drei Fehler gleichzeitig einbauen und nach dem Vorgehen oben beheben

{{ widget("k3", "programm_bughunt") }}

---

## 3.5 Bezeichner, Schlüsselwörter, Literale, Kommentare

In der Zeile `int alter = 30; // Jahre` stecken alle vier Grundbausteine der Sprache:

| Baustein | Beispiele | Bedeutung und Regeln |
|---|---|---|
| **Schlüsselwort** | `int`, `class`, `static`, `void` | Feste Bedeutung in C#, reserviert – als eigener Name nicht erlaubt |
| **Bezeichner** | `alter`, `anzahlKunden`, `Main` | Name, den jemand vergibt. Buchstaben, Ziffern, `_`; **nicht** mit Ziffer beginnen; keine Leerzeichen, Bindestriche oder Sonderzeichen |
| **Literal** | `30`, `3.14`, `"Hallo"`, `'A'`, `true` | Fester Wert im Code. Kommazahlen mit **Punkt**, Text in doppelten, ein einzelnes Zeichen in einfachen Anführungszeichen |
| **Kommentar** | `// bis zum Zeilenende`, `/* über mehrere Zeilen */` | Hinweis für Menschen – der Compiler ignoriert ihn |

Für Bezeichner gelten zusätzlich **Konventionen**, die der Compiler nicht prüft, dein Team aber schon: lokale Variablen in **camelCase** (`gesamtPreis`), Klassen, Methoden und Namensräume in **PascalCase** (`Program`, `WriteLine`, `ErstesProgramm`) – und immer **sprechende Namen**: `anzahlKunden` statt `a`.

Gute Kommentare erklären das **Warum**, nicht das Was: `// setzt alter auf 30` ist überflüssig, `// gesetzliches Mindestalter für den Tarif` hilft weiter. Mit `//` lässt sich Code auch vorübergehend abschalten („auskommentieren").

!!! warning "Zahl oder Text?"
    `42` ist eine Zahl, mit der du rechnen kannst. `"42"` ist ein Text aus den Zeichen 4 und 2. Diese Unterscheidung wird in Kapitel 4 und 5 wichtig.

{{ widget("k3", "kommentar_predict") }}

---

## Kurzübungen

{{ task(file="tasks/k3_01.yaml") }}

{{ task(file="tasks/k3_02.yaml") }}

{{ task(file="tasks/k3_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k3") }}

---

## Kapitel-Quiz

{{ widget("k3", "abschlussquiz") }}
