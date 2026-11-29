# Kapitel 4 – Variablen und Datentypen

{{ fortschritt(4) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Variablen **deklarieren**, **initialisieren** und ihnen neue Werte **zuweisen**
- Die wichtigsten Datentypen kennen und den **passenden Typ auswählen**
- `var` und `const` richtig einsetzen
- Den Unterschied zwischen **Werttypen** und **Referenztypen** erklären
</div>

---

## So gehst du vor

1. Lies die Abschnitte und bearbeite die interaktiven Bausteine direkt beim Lesen.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Ein Online-Shop speichert zu jedem Artikel: Bezeichnung, Preis, Lagerbestand und „ist lieferbar?".
    Schreibt in den Chat: **Womit davon kann man rechnen, womit nicht?** Was ginge schief, wenn der Computer alles einfach als Text speichern würde?

---

## 4.1 Variablen anlegen und verändern

Eine **Variable** ist ein benannter Speicherplatz – wie eine beschriftete Schublade: Das Etikett ist der **Name**, die Form der Schublade der **Datentyp**, und drin liegt genau **ein Wert**. In C# steht der Typ immer **vor** dem Namen.

```csharp
int punkte;                // Deklaration: Variable mit Typ und Namen anlegen
punkte = 10;               // Zuweisung: Wert speichern (die erste heißt Initialisierung)
int bonus = 5;             // Deklaration + Initialisierung in einem Schritt – der Normalfall
punkte = punkte + bonus;   // erst rechts rechnen, dann links speichern: punkte ist jetzt 15
```

Das `=` bedeutet nicht „ist gleich", sondern **„wird zu"**: Die rechte Seite wird berechnet, das Ergebnis links gespeichert – der alte Wert geht verloren.

!!! warning "Erst zuweisen, dann lesen"
    Eine lokale Variable ohne Wert darfst du nicht verwenden: `int anzahl; Console.WriteLine(anzahl);` führt zum Compilerfehler **CS0165**. Initialisiere Variablen deshalb direkt bei der Deklaration.

{{ widget("k4", "variable_leben") }}

---

## 4.2 Die wichtigsten Datentypen

Der Datentyp legt fest, **welche Werte** eine Variable aufnehmen kann und **was man mit ihr tun kann** – rechnen, vergleichen, aneinanderhängen.

| Typ | Wofür | Beispiel | Besonderheit |
|---|---|---|---|
| `int` | ganze Zahlen | `int anzahl = 42;` | Standard, ca. ±2,1 Milliarden |
| `long` | sehr große ganze Zahlen | `long einwohner = 8100000000L;` | Suffix `L` |
| `double` | Kommazahlen | `double temperatur = 21.5;` | im Code **Punkt** als Dezimaltrenner |
| `decimal` | Geldbeträge | `decimal preis = 19.99m;` | Suffix `m` ist Pflicht |
| `bool` | Wahrheitswert | `bool istAktiv = true;` | nur `true` oder `false` |
| `char` | **ein** Zeichen | `char note = 'A';` | **einfache** Anführungszeichen |
| `string` | Text | `string name = "Ada";` | **doppelte** Anführungszeichen |

Eine Zahl mit Punkt wie `19.99` ist für den Compiler immer ein `double`. Erst das Suffix `m` macht daraus ein `decimal`-Literal – ohne Suffix gibt es einen Compilerfehler.

{{ lab("range", "Datentyp-Labor: Passt der Wert in den Typ?") }}

---

## 4.3 Den passenden Typ wählen

Meist kommst du mit `int`, `double`, `string` und `bool` aus. Zwei Entscheidungen brauchen etwas Nachdenken.

**Geld gehört in `decimal`.** `double` rechnet intern binär und kann viele Dezimalbrüche nicht exakt darstellen. Für Messwerte ist das egal, bei Geld summieren sich die Abweichungen zu falschen Cent-Beträgen:

```csharp
double a = 0.1 + 0.2;
Console.WriteLine(a);        // 0,30000000000000004

decimal b = 0.1m + 0.2m;
Console.WriteLine(b);        // 0,3
```

Beim Rechnen mit `+`, `-`, `*` und `/` darfst du ein `int` mit einem `double` oder einem `decimal` mischen – das Ergebnis hat dann den Kommatyp: `4.99m * 3` ist ein `decimal`. Nur `double` und `decimal` lassen sich **nicht** direkt miteinander verrechnen; das meldet der Compiler als Fehler.

**Nicht alles aus Ziffern ist eine Zahl.** Mit einer Postleitzahl wie `01067` oder einer Telefonnummer rechnest du nie, und führende Nullen müssen erhalten bleiben – solche Werte gehören in einen `string`.

!!! info "Faustregel"
    Frag dich: **„Will ich damit rechnen?"** Nein → `string`. Ja: ganze Zahl → `int`, Geld → `decimal`, sonstige Kommazahl → `double`. Ja/Nein-Aussage → `bool`.

{{ widget("k4", "typwahl") }}

---

## 4.4 `var` und `const`

Mit **`var`** leitet der Compiler den Typ aus dem zugewiesenen Wert ab. Das ist nur eine Schreibabkürzung: Der Typ wird einmal festgelegt und bleibt für immer gleich. Eine **Konstante** (`const`) bekommt ihren Wert bei der Deklaration und darf danach nicht mehr geändert werden.

```csharp
var anzahl = 42;                  // int – vom Compiler abgeleitet
anzahl = "viele";                 // Fehler CS0029: string passt nicht in int

const decimal MwStSatz = 0.19m;   // Konstanten beginnen mit Großbuchstaben
MwStSatz = 0.07m;                 // Fehler CS0131: Konstante kann nicht geändert werden
```

Konstanten machen Code lesbarer (`MaxVersuche` sagt mehr als eine nackte `3`) und schützen vor versehentlichen Änderungen.

!!! info "Empfehlung für dieses Modul"
    Schreibe den Typ am Anfang **aus** (`int anzahl = 42;`). So trainierst du, in Datentypen zu denken.

---

## 4.5 Werttypen und Referenztypen

C# speichert Werte auf **zwei Arten** – den Unterschied merkst du beim Kopieren.

| | Werttyp | Referenztyp |
|---|---|---|
| Die Variable enthält … | den **Wert selbst** | einen **Verweis** auf ein Objekt im Speicher (Heap) |
| `b = a` kopiert … | den **Wert** – zwei unabhängige Werte | den **Verweis** – beide zeigen auf **dasselbe** Objekt |
| Beispiele | `int`, `long`, `double`, `decimal`, `bool`, `char` | `string`, Arrays (`int[]`), später Objekte |

Der einfachste Referenztyp ist ein **Array**, eine Liste mehrerer Werte desselben Typs: `int[] zahlen = { 1, 2, 3 };`. Auf einzelne Elemente greifst du per Index zu – er beginnt bei **0**: `zahlen[0]` ist die `1`, und `zahlen[0] = 99;` überschreibt sie. Mehr zu Arrays folgt in Kapitel 8.

!!! warning "Die häufigste Überraschung"
    `int[] b = a;` erzeugt **kein zweites Array**. Es gibt weiterhin nur eines – mit zwei Namen. `string` ist ebenfalls ein Referenztyp, aber **unveränderlich**: Jede „Änderung" erzeugt einen neuen String, deshalb verhält er sich beim Kopieren unauffällig.

{{ widget("k4", "referenzkopie") }}

!!! live "Live-Coding"
    Gemeinsam im Call, der Dozent teilt den Bildschirm:

    1. Variablen für einen Artikel anlegen (Bezeichnung, Preis als `decimal`, Bestand, lieferbar) und ausgeben.
    2. Absichtlich Fehler einbauen: `m`-Suffix weglassen, `'Text'` in einfachen Anführungszeichen – Fehlermeldungen gemeinsam lesen.
    3. `int b = a;` und `int[] y = x;` nebeneinander schreiben, jeweils die Kopie ändern, beide ausgeben.
    4. Haltepunkt setzen (++f9++), mit ++f10++ schrittweise ausführen und das Fenster **Lokal** beobachten.

---

## Kurzübungen

{{ task(file="tasks/k4_01.yaml") }}

{{ task(file="tasks/k4_02.yaml") }}

{{ task(file="tasks/k4_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k4") }}

---

## Kapitel-Quiz

{{ widget("k4", "abschlussquiz") }}
