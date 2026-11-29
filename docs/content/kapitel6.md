# Kapitel 6 – Operatoren

{{ fortschritt(6) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Mit **arithmetischen Operatoren** rechnen – inklusive Ganzzahldivision und Modulo
- Werte mit **Zuweisungsoperatoren** verändern und `++` / `--` richtig einsetzen
- Mit **Vergleichsoperatoren** und **logischen Operatoren** Bedingungen formulieren
- **Operator-Prioritäten** in der Übersicht kennen und Ausdrücke sicher lesen
</div>

---

## So gehst du vor

1. Lies die Abschnitte und bearbeite die interaktiven Bausteine direkt beim Lesen.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Was ergibt `7 / 2`? Und was ergibt `2 + 3 * 4`?
    Schreibt eure Antworten **in den Chat**, bevor es jemand ausprobiert – wir lösen im Call gemeinsam auf.

---

## 6.1 Rechnen: arithmetische Operatoren

Ein **Operator** verknüpft Werte zu einem neuen Wert. C# kennt die vier Grundrechenarten `+`, `-`, `*`, `/` und zusätzlich `%` (**Modulo**), den Rest einer Division. Drei Besonderheiten musst du kennen:

```csharp
// 1. Ganzzahldivision: int / int ergibt int – Nachkommastellen werden abgeschnitten
Console.WriteLine(7 / 2);      // 3
Console.WriteLine(7 / 2.0);    // 3,5 – sobald ein Operand double ist, wird mit Komma gerechnet

// 2. Modulo liefert den Rest
Console.WriteLine(14 % 2);     // 0  → Rest 0 heißt: 14 ist gerade
Console.WriteLine(135 / 60);   // 2  → 135 Minuten sind 2 volle Stunden ...
Console.WriteLine(135 % 60);   // 15 → ... und 15 Minuten Rest
Console.WriteLine(-7 / 2);     // -3 → auch bei negativen Zahlen wird abgeschnitten (Richtung 0)
Console.WriteLine(-7 % 2);     // -1 → der Rest behält das Vorzeichen der linken Zahl

// 3. Ist ein Operand ein Text, verkettet + (von links nach rechts)
Console.WriteLine("1" + 2 + 3);   // 123
Console.WriteLine(1 + 2 + "3");   // 33
```

!!! warning "Der häufigste Rechenfehler in C#"
    `double schnitt = summe / anzahl;` liefert bei zwei `int`-Variablen eine ganze Zahl. Der Typ links spielt für die Rechnung **keine Rolle** – entscheidend sind die Operanden rechts. Abhilfe: `(double)summe / anzahl`.

{{ widget("k6", "arithmetik") }}

---

## 6.2 Zuweisen und zählen

`=` ist kein „ist gleich" wie in der Mathematik, sondern eine **Zuweisung**: Erst wird die rechte Seite ausgerechnet, dann das Ergebnis links gespeichert. Für `x = x + 3` und ähnliche Muster gibt es Kurzformen:

| Kurzform | Bedeutet | `x` vorher 10 → nachher |
|---|---|---|
| `x += 3` | `x = x + 3` | `13` |
| `x -= 3` | `x = x - 3` | `7` |
| `x *= 3` | `x = x * 3` | `30` |
| `x /= 3` | `x = x / 3` | `3` |
| `x %= 3` | `x = x % 3` | `1` |
| `x++` / `x--` | um 1 erhöhen / verringern | `11` / `9` |

Bei `++` und `--` kommt es auf die Position an, sobald der Ausdruck **gleichzeitig weiterverwendet** wird: `b = a++` (Postfix) übergibt erst den alten Wert und erhöht danach, `b = ++a` (Präfix) erhöht zuerst. Schreibe `zaehler++;` am besten als eigene Anweisung – dann stellt sich die Frage nicht.

{{ widget("k6", "zuweisung") }}

---

## 6.3 Vergleichen und verknüpfen

**Vergleichsoperatoren** stellen eine Ja/Nein-Frage, das Ergebnis ist immer ein `bool`: `==` (gleich), `!=` (ungleich), `<`, `>`, `<=`, `>=`. Auch Texte lassen sich mit `==` vergleichen – Groß-/Kleinschreibung zählt. Achtung: `=` **weist zu**, `==` **vergleicht**.

**Logische Operatoren** verknüpfen mehrere `bool`-Werte:

| `a` | `b` | `a && b` (UND) | <code>a &#124;&#124; b</code> (ODER) | `!a` (NICHT) |
|---|---|---|---|---|
| `true` | `true` | `true` | `true` | `false` |
| `true` | `false` | `false` | `true` | `false` |
| `false` | `true` | `false` | `true` | `true` |
| `false` | `false` | `false` | `false` | `true` |

C# wertet von links nach rechts aus und **hört auf, sobald das Ergebnis feststeht** (*Kurzschlussauswertung*): Bei `false && …` und bei `true || …` wird die rechte Seite gar nicht mehr angeschaut.

!!! info "Kurzschluss als Schutz"
    `nenner != 0 && zahl / nenner > 2` stürzt nie ab: Ist `nenner` gleich 0, wird die Division übersprungen. Schreibe die **Schutzbedingung** deshalb immer zuerst.

{{ widget("k6", "logik") }}

---

## 6.4 Operator-Prioritäten

Stehen mehrere Operatoren in einem Ausdruck, entscheidet die **Priorität**, was zuerst ausgewertet wird – wie „Punkt vor Strich". Von **hoch** (zuerst) nach **niedrig** (zuletzt):

| Rang | Operatoren | Gruppe |
|---|---|---|
| 1 | `( )` · `x++` · `x--` | Klammern, Postfix |
| 2 | `!` · `-x` · `++x` · `--x` | Unär (ein Operand) |
| 3 | `*` · `/` · `%` | Punktrechnung |
| 4 | `+` · `-` | Strichrechnung |
| 5 | `<` · `>` · `<=` · `>=` | Vergleich |
| 6 | `==` · `!=` | Gleichheit |
| 7 | `&&` | Logisches UND |
| 8 | <code>&#124;&#124;</code> | Logisches ODER |
| 9 | `=` · `+=` · `-=` … | Zuweisung |

Bei gleichem Rang geht es von **links nach rechts**: `10 - 4 - 3` ergibt `3`. Merke dir **„Rechnen vor Vergleichen vor Logik"** und **„UND vor ODER"** – und setze im Zweifel Klammern: Sie kosten nichts und machen deine Absicht sichtbar.

Im Labor siehst du Schritt für Schritt, wie C# rechnet. **Erst vorhersagen, dann eintippen:**

1. `7 / 2 * 2` – warum kommt nicht `7` heraus?
2. `true || false && false` – setze Klammern so, dass `false` herauskommt.
3. `false && 1 / 0 == 1` – warum gibt es keinen Fehler? Und bei `true && 1 / 0 == 1`? (In Visual Studio lehnt der Compiler eine Division durch die feste Zahl `0` schon beim Build ab; mit einer Variable als Nenner verhält sich C# wie hier im Labor.)

{{ lab("expr", "Ausdrucks-Labor: Reihenfolge der Auswertung") }}

!!! live "Live-Coding"
    Bei geteiltem Bildschirm bauen wir einen **Zeit-Umrechner**:

    1. Sekunden mit `Convert.ToInt32(Console.ReadLine())` einlesen.
    2. Mit `/` und `%` in Stunden, Minuten und Sekunden zerlegen.
    3. Absichtlich `double anteil = sekunden / 86400;` schreiben – im Chat sammeln, warum immer `0` herauskommt.

---

## Kurzübungen

{{ task(file="tasks/k6_01.yaml") }}

{{ task(file="tasks/k6_02.yaml") }}

{{ task(file="tasks/k6_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k6") }}

---

## Kapitel-Quiz

{{ widget("k6", "abschlussquiz") }}
