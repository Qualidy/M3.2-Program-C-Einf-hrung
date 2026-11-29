# Kapitel 1 – Programmiersprachen und C\#

{{ fortschritt(1) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Programmiersprachen nach **Zweck** und **Paradigma** einordnen (imperativ, objektorientiert, funktional, Skript)
- Den Unterschied zwischen **Compiler** und **Interpreter** erklären
- Beschreiben, wie aus C#-Quellcode ein laufendes Programm wird (**.NET**, IL, CLR)
- **C#** im Vergleich zu **Python** verorten und typische Einsatzszenarien nennen
</div>

---

## So gehst du vor

1. Lies die Abschnitte und klappe die interaktiven Bausteine auf, um das Gelesene direkt auszuprobieren.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Welche Programmiersprachen kennst du bereits – auch nur dem Namen nach? Schreib sie in den Chat.
    Danach überlegen wir im Call: **Warum gibt es eigentlich so viele verschiedene Sprachen?**

---

## 1.1 Wozu so viele Programmiersprachen?

Ein Computer versteht nur **Maschinencode** – Folgen aus Nullen und Einsen. Programmiersprachen sind die Brücke zwischen dem, was Menschen ausdrücken wollen, und dem, was die Maschine ausführt. Weil die Aufgaben so unterschiedlich sind, gibt es nicht *die eine* beste Sprache, sondern passende Werkzeuge für unterschiedliche Zwecke.

| Zweck | Worauf es ankommt | Typische Sprachen |
|---|---|---|
| Geschäftsanwendungen, Web-Backends | Wartbarkeit, große Teams, Stabilität | **C#**, Java |
| Datenanalyse, KI, Automatisierung | schnell etwas ausprobieren, viele Bibliotheken | Python, R |
| Webseiten im Browser | läuft in jedem Browser | JavaScript, TypeScript |
| Betriebssysteme, Treiber, Embedded | Geschwindigkeit, Kontrolle über Hardware | C, C++, Rust |
| Systemadministration | Abläufe automatisieren | PowerShell, Bash |
| Datenbankabfragen | Daten beschreiben und abfragen | SQL |

Die Frage ist deshalb nie „Welche Sprache ist die beste?", sondern **„Welche Sprache passt zu dieser Aufgabe?"**

---

## 1.2 Programmierparadigmen

Ein **Paradigma** ist ein Denkmuster: die Art, wie man ein Problem in ein Programm zerlegt. Die meisten modernen Sprachen – auch C# – unterstützen **mehrere** Paradigmen.

| Paradigma | Grundidee | Beispiel-Sprachen |
|---|---|---|
| **Imperativ / prozedural** | Das Programm ist eine Folge von Anweisungen: „Tu erst dies, dann das." Variablen werden Schritt für Schritt verändert. | C, Pascal |
| **Objektorientiert (OOP)** | Daten und das dazugehörige Verhalten werden zu **Objekten** gebündelt. Baupläne dafür heißen **Klassen**. | C#, Java |
| **Funktional** | Das Programm besteht aus **Funktionen**, die Eingaben auf Ausgaben abbilden – möglichst ohne Daten zu verändern. | Haskell, F# |
| **Skriptsprachen** | Kein eigenes Paradigma, sondern ein Einsatzzweck: kurze Programme, die schnell geschrieben und direkt ausgeführt werden. | Python, PowerShell, Bash, JavaScript |

In dieser Woche arbeiten wir fast ausschließlich **imperativ** – das ist die Grundlage für alles Weitere. Objektorientierung folgt in einem späteren Modul.

{{ widget("k1", "paradigmen") }}

---

## 1.3 Compiler und Interpreter

Quellcode muss in etwas übersetzt werden, das der Computer ausführen kann. Dafür gibt es zwei Grundansätze:

| | Compiler | Interpreter |
|---|---|---|
| Arbeitsweise | Übersetzt das **gesamte Programm vorab** | Liest und führt das Programm **Anweisung für Anweisung** aus |
| Fehler | Viele Fehler fallen **vor dem Start** auf | Fehler fallen oft erst auf, **wenn die Zeile erreicht wird** |
| Geschwindigkeit | Ausführung meist schneller | Ausführung meist langsamer |
| Komfort | Zusätzlicher Übersetzungsschritt (Build) | Sofort ausprobieren, kein Build |
| Typische Vertreter | C, C++, Rust | Bash, PowerShell, klassisches JavaScript |

**C#** nutzt eine Mischform mit Zwischencode:

```mermaid
flowchart LR
    A([Quellcode<br>Program.cs]) -->|C#-Compiler<br>beim Build| B([Zwischencode IL<br>.dll / .exe])
    B -->|CLR mit JIT-Compiler<br>beim Start| C([Maschinencode])
    C --> D([Programm läuft])
```

1. Du schreibst **Quellcode** in einer `.cs`-Datei.
2. Beim **Build** übersetzt der **C#-Compiler** den Code in **IL** (*Intermediate Language*). Dabei prüft er Syntax und Typen – Fehler erscheinen sofort in Visual Studio.
3. Beim Start übersetzt die **CLR** (*Common Language Runtime*, die Laufzeitumgebung von .NET) den IL-Code mit dem **JIT-Compiler** (*Just in Time*) in Maschinencode für genau diesen Rechner.

**.NET** ist die Plattform dahinter: Laufzeitumgebung (CLR), eine große **Klassenbibliothek** (z. B. `Console`, `Math`) und Werkzeuge – kostenlos, Open Source, für Windows, Linux und macOS.

{{ widget("k1", "compiler_quiz") }}

---

## 1.4 C# im Überblick

C# (gesprochen *„C Sharp"*) wurde von Microsoft entwickelt und erschien 2002. Die Sprache wird laufend weiterentwickelt.

| Eigenschaft | Bedeutung |
|---|---|
| **Kompiliert** | Quellcode → IL → Maschinencode (siehe oben) |
| **Statisch typisiert** | Jede Variable hat einen festen Datentyp, der schon beim Build geprüft wird |
| **Objektorientiert** – und mehr | Unterstützt auch imperative und funktionale Programmierung |
| **Typsicher** | Der Compiler verhindert z. B., dass du Text in eine Zahl-Variable schreibst |
| **Automatische Speicherverwaltung** | Der *Garbage Collector* räumt nicht mehr benötigten Speicher auf |

**Typische Einsatzszenarien:** Windows-Anwendungen (WPF, .NET MAUI), Web-Anwendungen und APIs (ASP.NET Core), Spiele (Unity), Cloud-Dienste – und Konsolenprogramme, mit denen wir in diesem Modul starten.

Im folgenden Baustein gehst du ein kleines C#-Programm Zeile für Zeile durch:

{{ widget("k1", "erstes_programm") }}

---

## 1.5 C# und Python im Vergleich

Dasselbe Programm in beiden Sprachen – es fragt nach dem Alter und gibt aus, ob die Person volljährig ist:

=== "C#"

    ```csharp
    Console.Write("Wie alt bist du? ");
    int alter = int.Parse(Console.ReadLine());

    if (alter >= 18)
    {
        Console.WriteLine("Du bist volljährig.");
    }
    else
    {
        Console.WriteLine("Du bist minderjährig.");
    }
    ```

=== "Python"

    ```python
    alter = int(input("Wie alt bist du? "))

    if alter >= 18:
        print("Du bist volljährig.")
    else:
        print("Du bist minderjährig.")
    ```

| Merkmal | C# | Python |
|---|---|---|
| Übersetzung | Build vorab (Compiler → IL), dann CLR | Wird beim Start direkt vom Interpreter ausgeführt |
| Typisierung | **Statisch**: `int alter` – der Typ steht fest | **Dynamisch**: `alter` kann später auch Text enthalten |
| Blöcke | Geschweifte Klammern `{ }` | Einrückung |
| Anweisungsende | Semikolon `;` | Zeilenende |
| Fehler finden | Viele schon **beim Build** | Viele erst **zur Laufzeit** |
| Stärken | Große, langlebige Anwendungen; Performance; Werkzeugunterstützung | Schnelles Ausprobieren; Datenanalyse; KI; Skripte |

Gemeinsam ist beiden: Sie laufen auf Windows, Linux und macOS und unterstützen mehrere Paradigmen – auch die Objektorientierung. Python ist kürzer, C# ist strenger. Die Strenge hilft: Der Compiler findet Tipp- und Typfehler, **bevor** das Programm beim Kunden abstürzt.

{{ widget("k1", "csharp_vs_python") }}

---

## Kurzübungen

{{ task(file="tasks/k1_01.yaml") }}

{{ task(file="tasks/k1_02.yaml") }}

{{ task(file="tasks/k1_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k1") }}

---

## Kapitel-Quiz

{{ widget("k1", "abschlussquiz") }}
