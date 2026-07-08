# Variablen

Variablen speichern Werte. 

**Namenskonventionen:**

- snake_case, camelCase, PascalCase.  
- Muss mit einem Buchstaben oder Unterstrich beginnen,  
- Keine Leerzeichen, keine Sonderzeichen außer Unterstrich[_]  
- Reservierte Schlüsselwörter können nicht verwendet werden[z. B. if, else, while, for, def, class usw.]  
- Bei Variablen wird die Groß-/Kleinschreibung beachtet
```python
iq = 190
user_age = iq/4  # iq/4 is an expression, the line is called statement
a = user_age
print(a)
```

## Konstanten

Konstante Variable (konventionell Großbuchstaben verwenden) 
Permanenter Wert, der nicht geändert werden sollte
```python
PI = 3.14
```

## Dunder

__ Dunder-Methoden und -Variablen (doppelter Unterstrich) sind für die spezielle Verwendung in Python reserviert

_ einzelner Unterstrich (Konvention für „private“ Variablen)

## Mehrfachzuweisung
```python
a, b, c = 1, 2, 3 
```

## Erweiterte Zuweisungsoperatoren

+=, -=, *=, /=, //=, %=, **=

```python
a += 2      # equivalent to a = a + 2
```