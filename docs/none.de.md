## None Typ und integrierte Funktionen

#### None
- „None“ ist ein spezieller Datentyp in Python, der das **Fehlen eines Werts** oder einen **Nullwert** darstellt.
– Wird häufig als Standardrückgabewert für Funktionen verwendet, die nicht explizit etwas zurückgeben.
- Beispiel:
```python
result = print("Hello")
print(result)   # Output: None
```

### Allgemeine integrierte Funktionen

str() → Wandelt einen Wert in einen String um.
Beispiel: str(123) → „123“

int() → Wandelt einen Wert in eine Ganzzahl (ganze Zahl) um.
Beispiel: int("10") → 10

float() → Wandelt einen Wert in eine Gleitkommazahl um.
Beispiel: float("3.14") → 3.14

type() → Gibt den Typ einer Variablen oder eines Werts zurück.
Beispiel: type(5) → <class 'int'>

print() → Zeigt die Ausgabe auf der Konsole an.
Beispiel: print("Hello") → druckt Hello

len() → Gibt die Länge einer Sequenz (String, Liste, Tupel usw.) zurück.
Beispiel: len("Python") → 6

input() → Liest Benutzereingaben von der Konsole als String.
Beispiel:

```python
name = input("Enter your name: ")
print(name)
```
bool() → Konvertiert einen Wert in einen Booleschen Wert (True oder False).
Beispiel: bool(0) → Falsch, bool(5) → Wahr