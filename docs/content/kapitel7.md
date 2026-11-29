# Kapitel 7 – Verzweigungen

{{ fortschritt(7) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Mit **`if`**, **`else`** und **`else if`** Entscheidungen programmieren
- Bedingungen **kombinieren** und typische Fehler vermeiden
- Mit **`switch`** zwischen festen Werten unterscheiden
- Aus den Pfaden einer Verzweigung **Testfälle** ableiten
</div>

---

## So gehst du vor

1. Lies die Abschnitte und klappe die interaktiven Bausteine auf, um das Gelesene direkt auszuprobieren.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe. Zum Schluss folgt das **Kapitel-Quiz**.

!!! plenum "Gemeinsamer Einstieg"
    Bisher liefen unsere Programme stur von oben nach unten. Wo muss ein Programm **entscheiden**?
    Schreibt je ein Alltagsbeispiel als Satz mit **„Wenn …, dann …, sonst …"** in den Chat (Geldautomat, Online-Shop, Login …).

---

## 7.1 `if` und `else`

Mit `if` wird ein Block nur ausgeführt, **wenn eine Bedingung wahr ist**. Der optionale `else`-Block läuft, wenn sie **nicht** zutrifft – es wird also immer genau einer der beiden Blöcke ausgeführt. Das Muster kennst du aus dem Pseudocode:

=== "Pseudocode"

    ```text
    WENN alter >= 18 DANN
        Ausgabe "Du bist volljährig."
    SONST
        Ausgabe "Du bist minderjährig."
    ENDE WENN
    ```

=== "C#"

    ```csharp
    if (alter >= 18)
    {
        Console.WriteLine("Du bist volljährig.");
    }
    else
    {
        Console.WriteLine("Du bist minderjährig.");
    }
    ```

Die **Bedingung** steht in runden Klammern, der **Block** in geschweiften. Als Bedingung eignet sich alles aus Kapitel 6, was einen Wahrheitswert liefert: ein Vergleich, eine Verknüpfung mit `&&` oder `||`, eine `bool`-Variable. Eine Variable, die du **in** einem Block deklarierst, gilt nur bis zu dessen schließender Klammer – brauchst du sie danach noch, deklariere sie **vor** dem `if`.

!!! warning "Nur `bool` ist erlaubt"
    C# akzeptiert **keine Zahlen** als Bedingung. `if (anzahl)` ist ein Compilerfehler – schreibe, was du meinst: `if (anzahl > 0)`.

---

## 7.2 Mehrere Fälle: `else if`

Gibt es mehr als zwei Möglichkeiten, hängst du weitere Bedingungen mit `else if` an. C# prüft **von oben nach unten** und führt den **ersten** Block aus, dessen Bedingung zutrifft – alle weiteren werden übersprungen. Geh den Notenrechner mit 73 Punkten Schritt für Schritt durch:

{{ widget("k7", "notenrechner") }}

!!! warning "Die Reihenfolge zählt"
    Stünde `punkte >= 60` ganz oben, bekäme auch jemand mit 95 Punkten nur „befriedigend" – die erste passende Bedingung gewinnt. Sortiere **vom speziellsten zum allgemeinsten Fall**.

---

## 7.3 Bedingungen kombinieren – und typische Fehler

Hängt eine Entscheidung von mehreren Dingen ab, kannst du Bedingungen mit `&&` und `||` **kombinieren** (`if (alter >= 18 && hatTicket)`) oder `if`-Anweisungen **verschachteln**. Verschachteln lohnt sich, wenn jeder Fall eine eigene Meldung braucht; mehr als zwei bis drei Ebenen werden aber schnell unlesbar.

Die folgenden Fehler sind tückisch, weil das Programm meist **trotzdem startet** – es tut nur nicht, was du wolltest:

| Fehler | Beispiel | Was passiert |
|---|---|---|
| Semikolon nach der Bedingung | `if (alter >= 18);` | Das `if` endet am Semikolon, der Block dahinter läuft **immer**. |
| `=` statt `==` | `if (istAktiv = false)` | Bei `bool` wird **zugewiesen** statt verglichen. |
| Fehlende Klammern | zwei eingerückte Zeilen ohne `{ }` | Nur die **erste** Anweisung gehört zum `if` – Einrückung zählt nicht. |
| Überlappende Bereiche | erst `>= 60`, dann `>= 90` | Der speziellere Fall wird nie erreicht. |

Setze deshalb **immer** geschweifte Klammern, auch bei nur einer Anweisung – und lies die Warnungen des Compilers.

{{ widget("k7", "typische_fehler") }}

---

## 7.4 Die `switch`-Anweisung

Vergleichst du **eine** Variable mit mehreren **festen Werten** (Menüpunkte, Wochentage, Rechenzeichen), ist `switch` übersichtlicher als eine lange `else if`-Kette:

```csharp
switch (auswahl)
{
    case 1:                                   // "Falls auswahl 1 ist ..."
        Console.WriteLine("Neues Spiel");
        break;                                // beendet den Fall
    case 2:
    case 3:                                   // zwei Werte, ein Block
        Console.WriteLine("Spiel laden");
        break;
    default:                                  // kein case passt – wie else
        Console.WriteLine("Ungültige Auswahl");
        break;
}
```

`switch` funktioniert unter anderem mit `int`, `char` und `string`. Bei Text stehen die Werte in Anführungszeichen (`case "DE":`), und wie bei `==` zählt die Groß-/Kleinschreibung. Für **Bereiche** (`>= 60`), **Kombinationen** (`&&`) oder **verschiedene Variablen** brauchst du weiterhin `if` – jedes `switch` lässt sich als `else if`-Kette schreiben, umgekehrt nicht.

!!! warning "Kein stilles Durchfallen"
    Enthält ein `case` Anweisungen, **muss** er mit `break` enden – sonst meldet der Compiler einen Fehler. Nur leere `case`-Marken dürfen direkt aufeinander folgen.

{{ widget("k7", "switch_ausgabe") }}

---

## 7.5 Verzweigungen testen

Jede Verzweigung schafft zusätzliche **Pfade** durch dein Programm – ein einzelner Testlauf reicht nicht mehr. So leitest du Testfälle ab:

1. **Jeder Pfad einmal:** ein Testfall pro `if`-, `else if`-, `else`- und `case`-Block.
2. **Grenzwerte:** der Grenzwert selbst sowie der Wert direkt **darunter** und **darüber** – dort versteckt sich `>` statt `>=`.
3. **Ungültige Eingaben:** Text statt Zahl, negative Werte, leere Eingabe.

Beispiel für `if (alter >= 18)`:

| Nr. | Eingabe | Warum dieser Fall? | Erwartete Ausgabe | Tatsächlich |
|---|---|---|---|---|
| 1 | `30` | Normalfall „true" | volljährig | |
| 2 | `17` | direkt unter der Grenze | minderjährig | |
| 3 | `18` | genau die Grenze | volljährig | |
| 4 | `19` | direkt über der Grenze | volljährig | |
| 5 | `abc` | ungültige Eingabe | Fehlermeldung, kein Absturz | |

Trage die **erwartete Ausgabe** ein, **bevor** du das Programm startest. Diese Tabellenform brauchst du in den Praxis-Teilen immer wieder.

{{ widget("k7", "testfaelle") }}

!!! live "Live-Coding"
    Bei geteiltem Bildschirm bauen wir einen **Mini-Taschenrechner**:

    1. Zwei ganze Zahlen und ein Rechenzeichen einlesen, mit `switch` auswerten.
    2. `default` ergänzen und im `case "/"` die Division durch 0 mit `if` abfangen.
    3. Ein `break` löschen – die Fehlermeldung gemeinsam lesen. Testfälle sammeln wir im Chat.

---

## Kurzübungen

{{ task(file="tasks/k7_01.yaml") }}

{{ task(file="tasks/k7_02.yaml") }}

{{ task(file="tasks/k7_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k7") }}

---

## Kapitel-Quiz

{{ widget("k7", "abschlussquiz") }}
