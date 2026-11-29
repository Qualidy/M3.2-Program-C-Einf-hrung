# Kapitel 9 – Methoden

{{ fortschritt(9) }}

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Programme in überschaubare **Anweisungsfolgen** gliedern und Logik in **Methoden** kapseln
- Methoden mit **Parametern** und **Rückgabewerten** schreiben und aufrufen
- Erklären, was eine **Signatur** ist, und **Überladung** im Überblick einordnen
- Eine kleine Anwendung nach dem Muster **Eingabe → Verarbeitung → Ausgabe** planen, implementieren, **dokumentieren** und **testen**
</div>

---

## So gehst du vor

1. Lies die Abschnitte 9.1 bis 9.4 und klappe die interaktiven Bausteine auf, um das Gelesene direkt auszuprobieren.
2. Bearbeite die **Kurzübungen**.
3. Im **Praxis-Teil** arbeitest du mehrere Stunden an einer zusammenhängenden Aufgabe – Etappe für Etappe.
4. Schließe die Woche mit dem **Wochenrückblick-Quiz** ab.

!!! plenum "Gemeinsamer Einstieg"
    Im Praxis-Teil gestern stand der Block „fragen, prüfen, wiederholen" dreimal fast identisch im Programm.
    Schreib in den Chat: **Was passiert, wenn darin ein Fehler steckt – oder die Fehlermeldung anders lauten soll?**

---

## 9.1 Warum Methoden – und wie sie aufgebaut sind

Eine **Methode** ist ein benannter Block von Anweisungen. Du schreibst ihn **einmal** und rufst ihn über seinen Namen **beliebig oft** auf. Das vermeidet Wiederholungen, macht `Main` lesbar wie ein Inhaltsverzeichnis und erlaubt es, jede Methode einzeln zu testen. Du benutzt Methoden schon seit Montag: `Console.WriteLine(...)`, `int.Parse(...)` und `Main` selbst.

```csharp
internal class Program
{
    static void Main(string[] args)
    {
        int ergebnis = Addiere(3, 4);       // Aufruf
        Console.WriteLine(ergebnis);
    }

    // Methodenkopf: Modifizierer, Rückgabetyp, Name, Parameterliste
    static int Addiere(int a, int b)
    {
        int summe = a + b;                  // Rumpf
        return summe;                       // Ergebnis zurückgeben
    }
}
```

- **Rückgabetyp** (`int`): Datentyp des Ergebnisses. Liefert die Methode nichts zurück, steht dort `void`.
- **Name** (`Addiere`): PascalCase, beginnt mit einem Verb – `BerechneSumme`, `ZeigeMenue`, `IstGueltig`.
- **Parameterliste** (`int a, int b`): welche Werte die Methode erwartet. Leere Klammern `()`, wenn sie nichts braucht.
- **`static`**: Die Methode lässt sich direkt aus `Main` aufrufen. Die Details folgen im OOP-Modul – bis dahin schreiben wir es immer dazu.

Methoden stehen **in der Klasse neben `Main`** – nie in `Main` hinein. Ihre Reihenfolge ist egal, und jede Methode darf selbst weitere Methoden aufrufen.

!!! info "DRY – Don't Repeat Yourself"
    Wenn du Code **kopierst und leicht anpasst**, fehlt fast immer eine Methode. Was sich zwischen den Kopien unterscheidet, wird zum **Parameter**.

{{ widget("k9", "methodenkopf_cloze") }}

---

## 9.2 Aufruf, Parameter und Rückgabewert

Beim Aufruf `Addiere(3, 4)` stehen in den Klammern die **Argumente** – die konkreten Werte. Die **Parameter** `a` und `b` sind die Platzhalter in der Definition. Anzahl, Reihenfolge und Typen müssen zusammenpassen.

=== "Mit Rückgabewert"

    ```csharp
    static int Verdopple(int zahl)
    {
        return zahl * 2;
    }

    // Aufruf: Das Ergebnis wird weiterverwendet
    int doppelt = Verdopple(21);
    ```

=== "Ohne Rückgabewert (void)"

    ```csharp
    static void ZeigeTrennlinie()
    {
        Console.WriteLine("--------------------");
    }

    // Aufruf: steht als eigene Anweisung
    ZeigeTrennlinie();
    ```

- `return` **beendet** die Methode sofort. Eine Methode mit Rückgabetyp muss auf jedem Weg mit `return wert;` enden.
- Argumente werden **kopiert**: Ändert die Methode ihren Parameter, bleibt die Variable des Aufrufers unverändert. Ein Ergebnis kommt nur über `return` zurück.
- Parameter und Variablen einer Methode sind **lokal**: Sie existieren nur, solange die Methode läuft, und sind außerhalb unbekannt.

{{ widget("k9", "aufruf_trace") }}

---

## 9.3 Signatur und Überladung

Die **Signatur** einer Methode besteht aus ihrem **Namen** und den **Typen ihrer Parameter in ihrer Reihenfolge**. Rückgabetyp und Parameternamen gehören **nicht** dazu.

Mehrere Methoden dürfen **denselben Namen** tragen, solange sich ihre Signaturen unterscheiden. Das heißt **Überladung** (*Overloading*); der Compiler wählt anhand der Argumente die passende Variante.

```csharp
static int Addiere(int a, int b)                { return a + b; }
static int Addiere(int a, int b, int c)         { return a + b + c; }   // andere Anzahl
static double Addiere(double a, double b)       { return a + b; }       // andere Typen

// Aufrufe:
Addiere(1, 2);         // erste Variante
Addiere(1, 2, 3);      // zweite Variante
Addiere(1.5, 2.5);     // dritte Variante
```

Du nutzt Überladung längst: `Console.WriteLine` gibt es für `string`, `int`, `double`, `bool` und viele weitere Typen.

!!! warning "Nur der Rückgabetyp reicht nicht"
    Zwei Methoden, die sich **nur im Rückgabetyp** oder **nur in den Parameternamen** unterscheiden, haben dieselbe Signatur – der Compiler meldet einen Fehler.

{{ widget("k9", "ueberladung_sort") }}

---

## 9.4 Ein Programm mit Methoden strukturieren

Ein gut gegliedertes Programm zeigt das **EVA-Prinzip** aus Kapitel 2 direkt im Code: `Main` enthält nur die Abfolge der Schritte, die Details stecken in **Eingabe-**, **Verarbeitungs-** und **Ausgabe-Methoden**. Verarbeitungs-Methoden kommen ohne `Console` aus – so kannst du sie mit festen Werten testen.

```csharp
static void Main(string[] args)
{
    int laenge = LiesGanzzahl("Länge in m: ");          // Eingabe
    int breite = LiesGanzzahl("Breite in m: ");
    int flaeche = BerechneFlaeche(laenge, breite);      // Verarbeitung
    Console.WriteLine("Fläche: " + flaeche + " m²");    // Ausgabe
}

static int BerechneFlaeche(int laenge, int breite)
{
    return laenge * breite;
}

// Fragt so lange, bis eine gültige ganze Zahl eingegeben wurde
static int LiesGanzzahl(string frage)
{
    int zahl;
    bool gueltig;
    do
    {
        Console.Write(frage);
        gueltig = int.TryParse(Console.ReadLine(), out zahl);
        if (!gueltig)
        {
            Console.WriteLine("Bitte eine ganze Zahl eingeben.");
        }
    } while (!gueltig);
    return zahl;
}
```

`LiesGanzzahl` ist das Muster aus Kapitel 8 – ab jetzt schreibst du es **einmal** und verwendest es in jedem Programm.

!!! live "Live-Coding"
    1. Ausgangspunkt: Brutto-Berechnung für drei Artikel – dreimal kopierter Code in `Main`.
    2. Methode `BerechneBrutto(double netto)` herausziehen und dreimal aufrufen.
    3. Zweiten Parameter `steuersatz` ergänzen – was meldet der Compiler an den Aufrufstellen?
    4. Mit ++f11++ im Debugger in die Methode hineinspringen und die lokalen Variablen beobachten.

{{ widget("k9", "methoden_bughunt") }}

---

## Kurzübungen

{{ task(file="tasks/k9_01.yaml") }}

{{ task(file="tasks/k9_02.yaml") }}

{{ task(file="tasks/k9_03.yaml") }}

---

## Praxis-Teil

{{ praxis("k9") }}

---

## Kapitel-Quiz

Der Wochenrückblick: Fragen aus der ganzen Woche.

{{ widget("k9", "abschlussquiz") }}
