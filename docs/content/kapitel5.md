# Kapitel 5 – Konvertierungen und Null-Werte

{{ fortschritt(5) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- **Implizite** und **explizite** Konvertierungen unterscheiden und Informationsverlust erkennen
- Text in Zahlen umwandeln – mit `Parse`, `TryParse` und `Convert`
- Benutzereingaben **absturzsicher** verarbeiten
- Erklären, was `null` bedeutet, und mit **Nullable-Typen** und `??` sicher damit umgehen
</div>

---

## So gehst du vor

1. Lies die Abschnitte und bearbeite die interaktiven Bausteine direkt beim Lesen.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Ein Programm fragt: „Wie alt bist du?" Jemand tippt `zwölf`, jemand anderes drückt nur ++enter++.
    Schreibt in den Chat: **Was soll das Programm in diesen Fällen tun?**

---

## 5.1 Implizit und explizit konvertieren

Jede Variable hat einen festen Typ – trotzdem müssen Werte ständig von einem Typ in einen anderen überführt werden.

Die **implizite Konvertierung** passiert automatisch, weil garantiert nichts verloren geht: Der Zieltyp ist „größer" (`int` → `long` → `double`). In die Gegenrichtung verlangt der Compiler einen **Cast** – den Zieltyp in runden Klammern. Damit bestätigst du, dass du einen Verlust in Kauf nimmst.

```csharp
int anzahl = 42;
double komma = anzahl;        // implizit: 42 wird zu 42.0

double preis = 3.99;
int falsch = preis;           // Fehler CS0266: geht nicht implizit
int euro = (int)preis;        // explizit (Cast): 3
```

Zwischen `double` und `decimal` wandelt C# **nie** automatisch um – hier brauchst du in beide Richtungen einen Cast, etwa `(decimal)liter * literpreis`. Ein Cast gilt nur für den Wert direkt dahinter; soll eine ganze Rechnung umgewandelt werden, klammerst du sie: `(int)(a + b)`.

!!! warning "Ein Cast schneidet ab – er rundet nicht"
    `(int)3.99` ergibt `3`, nicht `4`. Und passt ein Wert gar nicht in den Zieltyp (z. B. 3 Milliarden in ein `int`), entsteht **ohne Fehlermeldung** ein falsches Ergebnis (Überlauf). Die Verantwortung liegt bei dir.

{{ widget("k5", "casts") }}

---

## 5.2 Text in Zahlen umwandeln: `Parse`

`Console.ReadLine()` liefert **immer Text** – auch bei der Eingabe `42` bekommst du den String `"42"`. Ein Cast hilft hier nicht (`(int)"42"` ist ein Compilerfehler): Text muss **interpretiert** (*geparst*) werden. Zurück geht es mit `ToString()`.

```csharp
int alter = int.Parse("42");             // 42
double groesse = double.Parse("1,82");   // 1.82 (auf deutschem System)
string text = alter.ToString();          // "42"

int kaputt = int.Parse("zwölf");         // 💥 FormatException – das Programm bricht ab
```

Kann der Text nicht als Zahl gelesen werden, wirft `Parse` eine **Ausnahme** (*Exception*): `FormatException` bei ungültigem oder leerem Text (für `int.Parse` ist schon `"17,0"` ungültig), `OverflowException` bei zu großen Zahlen, `ArgumentNullException` bei `null`.

!!! warning "Kultur: Komma oder Punkt?"
    Im **Quellcode** schreibst du `1.82`. Bei **Ein- und Ausgabe** gilt die Spracheinstellung des Betriebssystems: Auf einem deutschen Windows ist das **Komma** das Dezimaltrennzeichen und der Punkt das Tausendertrennzeichen. `double.Parse("3.5")` ergibt dort **35**!

Teste im Labor nacheinander `3.5`, `3,5`, `1.000` und eine leere Eingabe – jeweils in beiden Kulturen. Setze dann den Haken bei `s = null`.

{{ lab("parse", "Parse-Labor: Was passiert mit dieser Eingabe?") }}

---

## 5.3 Sicher umwandeln: `TryParse`

Ein Programm, das bei einem Tippfehler abstürzt, ist unbrauchbar. `TryParse` **versucht** die Umwandlung und meldet per `bool`, ob es geklappt hat – ganz ohne Ausnahme. Das Ergebnis landet in der `out`-Variable, die dabei gleich deklariert wird; bei Misserfolg steht dort `0`. `Parse` und `TryParse` gibt es für jeden Zahlentyp, z. B. `double.TryParse` und `decimal.Parse`.

Das typische Muster nutzt eine Verzweigung. Das `if` lernst du in **Kapitel 7** genau kennen – lies es hier als „wenn … sonst …":

```csharp
Console.Write("Wie alt bist du? ");
string? eingabe = Console.ReadLine();

if (int.TryParse(eingabe, out int alter))
{
    Console.WriteLine("Nächstes Jahr bist du " + (alter + 1) + ".");
}
else
{
    Console.WriteLine("Das war keine gültige ganze Zahl.");
}
```

!!! info "Merke"
    **`Parse`** für Texte, die *sicher* eine Zahl enthalten. **`TryParse`** für alles, was ein Mensch eingetippt hat.

{{ widget("k5", "tryparse_ablauf") }}

!!! live "Live-Coding"
    Gemeinsam im Call, der Dozent teilt den Bildschirm:

    1. Alter mit `int.Parse(Console.ReadLine())` einlesen, starten und `zwölf` eingeben – den Absturz gemeinsam ansehen.
    2. Auf `int.TryParse` umbauen und beide Fälle testen.
    3. Körpergröße mit `double.TryParse` einlesen: einmal `1,82`, einmal `1.82` – Ergebnisse im Chat vergleichen.

---

## 5.4 `Convert` und alle Wege im Vergleich

Die Klasse `Convert` wandelt zwischen fast allen Grundtypen um, z. B. `Convert.ToInt32("42")` oder `Convert.ToDouble("2,5")`. (`Int32` ist der .NET-Name für `int`.) Zwei Besonderheiten: `Convert` **rundet** Kommazahlen, statt abzuschneiden – und liefert bei `null` einfach `0`.

| | Cast `(int)x` | `int.Parse(s)` | `int.TryParse(s, out …)` | `Convert.ToInt32(x)` |
|---|---|---|---|---|
| Ausgangstyp | Zahlentypen | nur `string` | nur `string` | fast alles |
| `2.9` → `int` | `2` (abgeschnitten) | – | – | `3` (gerundet) |
| Ungültiger Text | Compilerfehler | 💥 Ausnahme | `false` | 💥 Ausnahme |
| `null` | – | 💥 Ausnahme | `false` | `0` |
| Typischer Einsatz | zwischen Zahlentypen | Text aus sicherer Quelle | **Benutzereingaben** | beliebige Grundtypen |

!!! info "Runden bei genau ,5"
    `Convert.ToInt32(2.5)` ergibt `2`, `Convert.ToInt32(3.5)` ergibt `4`: Bei genau ,5 wird zur **geraden** Zahl gerundet (*Banker's Rounding*).

---

## 5.5 `null` und Nullable-Typen

Eine Variable eines **Referenztyps** enthält einen Verweis auf ein Objekt. `null` bedeutet: Sie zeigt auf **gar nichts**. Das ist nicht dasselbe wie der leere Text `""` – wer auf `null` zugreift (z. B. mit `name.Length`, der Anzahl der Zeichen eines Textes), löst eine **`NullReferenceException`** aus, einen der häufigsten Laufzeitfehler.

Deshalb unterscheidet C# `string` („hier steht immer ein Text") und `string?` („hier kann `null` stehen"). Mit einem Fragezeichen dürfen auch Werttypen „keine Angabe" enthalten: `int?`.

```csharp
string? spitzname = null;
string anzeige = spitzname ?? "Unbekannt";    // ?? = „falls null, nimm den Ersatzwert"
Console.WriteLine(spitzname?.Length ?? 0);    // ?. = „nur zugreifen, wenn nicht null" → 0

int? note = null;                             // noch keine Note vergeben
Console.WriteLine(note.HasValue);             // False
note = 2;
Console.WriteLine(note.Value);                // 2 – bei null gäbe es hier eine Ausnahme
```

!!! info "Die grüne Wellenlinie bei `Console.ReadLine()`"
    `ReadLine()` gibt `string?` zurück, denn ohne weitere Eingabe liefert es `null`. `string eingabe = Console.ReadLine();` erzeugt deshalb die **Warnung CS8600** (kein Fehler). Sauber: `string eingabe = Console.ReadLine() ?? "";`

{{ widget("k5", "nullable_predict") }}

---

## Kurzübungen

{{ task(file="tasks/k5_01.yaml") }}

{{ task(file="tasks/k5_02.yaml") }}

{{ task(file="tasks/k5_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k5") }}

---

## Kapitel-Quiz

{{ widget("k5", "abschlussquiz") }}
