## Reguläre Ausdrücke

**Reguläre Ausdrücke (Regex) sind Muster, die zum Abgleichen, Suchen und Validieren von Zeichenfolgen verwendet werden.** 
Python bietet das integrierte „re“-Modul für die Arbeit mit Regex.

### Einfaches Validierungsbeispiel

```python
import re

pattern = re.compile('this')
string = 'search inside of this text please!'


match = re.search('this', string)       # returns a match object if 'this' is found in the string, otherwise returns None
match1 = pattern.search(string)          # same as above, using compiled pattern

print(match.start())   # starting index
print(match.end())     # ending index
print(match.span())    # (start, end) tuple
print(match.group())   # matched text

a = pattern.findall(string)          # returns a list of all occurrences of 'this' in the string
b = pattern.fullmatch(string)       # checks if the entire string matches the pattern, returns a match object if it does, otherwise returns None
c = pattern.match(string)           # checks for a match only at the beginning of the string, returns a match object if it does, otherwise returns None
```

#### Gruppen in Regex
Sie können Gruppen mithilfe von Klammern () erfassen.

```python
pattern1 = re.compile(r"([a-zA-Z]).([a])")
string1 = 'search inside of this text please!'
match1 = pattern1.search(string1)
print(match1.group())        # returns a tuple of all the groups in the pattern that match the string
```

### E-Mail-Validierung

```python
email_pattern = re.compile(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$')

email = "whatever@gmail.com"

a = email_pattern.search(email)
print(a)

if email_pattern.match(email):
    print("Valid email address")
else:
    print("Invalid email address")
```

### Passwortvalidierung
Beispiel: mindestens 8 Zeichen, Buchstaben, Zahlen und Sonderzeichen $%#@.

```python
password_pattern = re.compile(r'^[a-zA-Z0-9$%#@]{8,}\d$')
password = "password123$1"

check = password_pattern.fullmatch(password)
print(check)
```

### 🔗 Nützliche Regex-Ressourcen
- **Regex101 (Interaktiver Regex-Tester)**: [Regex101](https://regex101.com)  
- **Offizielle Python-Dokumentation**: [Python re – Operationen mit regulären Ausdrücken](https://docs.python.org/3/library/re.html)  
- **RegexOne (Interaktives Regex-Tutorial)**: [RegexOne](https://regexone.com)