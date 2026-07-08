# Vollständiges Modulverzeichnis
Eine ausführliche Aufschlüsselung aller in Ihrem Handbuch verwendeten Dienstprogramme, integrierten Module und Enterprise-Upgrade-Optionen.

---

## 1. Kerndienstprogramme und Standardbibliothek
Integrierte Pakete für tägliche Programmieraufgaben, Sicherheit und automatisiertes Debugging.

### Systemnavigation („pathlib“ vs. „os“)

* [**`pathlib`**](https://docs.python.org/3/library/pathlib.html)  
  **Was es tut:** Bietet einen modernen, plattformübergreifenden, objektorientierten Ansatz, um Dateien zu finden und Systempfade ohne Syntaxfehler zu verwalten.
  * **Schlüsselmethoden:** `Path.cwd()`, `Path.exists()`, `Path.mkdir()`, `Path.read_text()`
* [**`os`**](https://docs.python.org/3/library/os.html)  
  **Was es tut:** Bietet Betriebssystemsteuerungen auf niedriger Ebene und verarbeitet Umgebungsvariablen.
  * **Schlüsselmethoden:** `os.listdir()`, `os.environ.get()`, `os.system()`

> **Kontext:** `pathlib` ist sicherer und moderner; „os“ bleibt für das Lesen versteckter Umgebungsvariablen von entscheidender Bedeutung.
```python
from pathlib import Path
import os

# --- Pathlib Example ---
# Automatically handles forward/backward slashes regardless of OS (Windows vs Mac)
current_path = Path.cwd()
new_folder = current_path / "data_storage_bin"

if not new_folder.exists():
    new_folder.mkdir()
    print(f"Created folder at: {new_folder}")

# --- OS Example ---
# Safely fetch an environment variable without crashing if it doesn't exist
cloud_db_uri = os.environ.get('PRODUCTION_DATABASE_URL', 'sqlite:///fallback.db')
print(f"Database URI loaded: {cloud_db_uri}")
```

### Berechnungen und Logik („math“ und „functools“)

* [**`math`**](https://docs.python.org/3/library/math.html)[cite: 1]  
  **Was es macht:** Schnelle mathematische Funktionen wie Arithmetik, Trigonometrie und Logarithmen[zitieren: 1].
  * **Schlüsselmethoden:**
    * `math.ceil()`: Rundet auf die nächste ganze Zahl auf[cite: 1].
    * `math.floor()`: Rundet auf die nächste Ganzzahl ab[cite: 1].
    * `math.sqrt()`: Gibt die Quadratwurzel einer Zahl zurück[cite: 1].

* [**`functools`**](https://docs.python.org/3/library/functools.html)[cite: 1]  
  **Was es tut:** Tools für Funktionen „höherer Ordnung“, die auf andere Funktionen einwirken oder diese zurückgeben [zitieren: 1].
  * **Schlüsselmethoden:**
    * `lru_cache()`: Speichert Funktionsergebnisse im Speicher, um redundante Berechnungen zu überspringen[cite: 1].
    * „reduce()“: Wendet eine Funktion kumulativ auf eine Sequenz an, um einen einzelnen Wert zu erreichen[zitieren: 1].
    
```python
import math
from functools import lru_cache, reduce

# --- Math Example ---
items_count = 105
# Always rounds up to next full page (11)
pages_needed = math.ceil(items_count / 10) 

# --- Functools Caching Example ---
@lru_cache(maxsize=128)
def heavy_step(n):
    # Runs once; future identical calls pull from memory
    return n * n

# --- Functools Reduce Example ---
# Multiplies all numbers in sequence: (1*2*3*4)
compounded = reduce(lambda x, y: x * y, [1, 2, 3, 4])
```

### Strings, Speicherung und Zeit („re“, „json“, „time“)

* [**`re`**](https://docs.python.org/3/library/re.html)  
  **Was es tut:** Erweiterte Text-Engines für reguläre Ausdrücke, die zum Suchen, Abgleichen oder Ersetzen bestimmter Textmuster verwendet werden.
  * **Schlüsselmethoden:**
    * `re.compile()`: Speichert ein Regex-Muster für eine schnellere wiederholte Verwendung.
    * `re.search()`: Überprüft eine Zeichenfolge auf die erste Übereinstimmung eines Musters.
    * `re.findall()`: Extrahiert alle passenden Muster aus dem Text in eine Liste.
    * `re.sub()`: Ersetzt Vorkommen eines Musters durch neuen Text.

* [**`json`**](https://docs.python.org/3/library/json.html)  
  **Was es tut:** Konvertiert Python-Datenstrukturen (Wörterbücher/Listen) in websichere JSON-Strings und umgekehrt.
  * **Schlüsselmethoden:**
    * „json.dumps()“: Serialisiert ein Python-Objekt in einen JSON-String.
    * „json.loads()“: Deserialisiert einen JSON-String zurück in ein Python-Objekt.

* [**`time`**](https://docs.python.org/3/library/time.html)  
  **Was es tut:** Mit Systemuhren arbeiten, die Codeleistung messen und Ausführungsverzögerungen verursachen.
  * **Schlüsselmethoden:**
    * „time.time()“: Gibt den Zeitstempel der aktuellen Epoche in Sekunden zurück.
    * „time.sleep()“: Hält die Programmausführung für eine angegebene Dauer an.
    
```python
import re
import json
import time

# --- RE (Regex) Example ---
text = "Contact security-ops@domain.com or admin@domain.com."
email_pattern = re.compile(r'[\w\.-]+@[\w\.-]+\.\w+')

# Extracts all matches into a list
emails = email_pattern.findall(text)  
# Replaces matching emails with protected placeholder text
masked_text = email_pattern.sub("[REDACTED]", text)  

# --- JSON Example ---
config = {"status": "online", "nodes": [101, 102]}
# Dict to JSON string
json_str = json.dumps(config)  
# JSON string back to Dict
original_dict = json.loads(json_str)  

# --- Time Example ---
# Start timer
start = time.time()  
# Pause execution for 0.5 seconds
time.sleep(0.5)      
# Calculate duration
elapsed = time.time() - start
```

### Protokollierung, Systemsteuerung und Tests („logging“, „subprocess“, „unittest“)

* [**`Protokollierung`**](https://docs.python.org/3/library/logging.html)  
  **Was es tut:** Konfiguriert und zeichnet strukturierte Systemmeldungen (Informationen, Warnungen, Fehler) auf, anstatt temporäre „print()“-Anweisungen zu verwenden.
  * **Schlüsselmethoden:**
    * `logging.basicConfig()`: Richtet die globale Logger-Konfiguration ein (Ziel, Format und Ebene).
    * `logging.info()`: Zeichnet Diagnosemeldungen zur Verfolgung des allgemeinen Programmausführungsflusses auf.
    * „logging.error()“: Zeichnet schwerwiegende Probleme oder Ausnahmen auf, ohne das Programm zum Absturz zu bringen.

* [**`subprocess`**](https://docs.python.org/3/library/subprocess.html)  
  **Was es tut:** Führt externe Terminalbefehle und Systemanwendungen direkt aus Ihrem Python-Skript aus.
  * **Schlüsselmethoden:**
    * „subprocess.run()“: Ruft einen Systembefehl auf, wartet auf dessen Abschluss und sammelt das Ergebnis.
    * „subprocess.Popen()“: Erzeugt einen lang laufenden Hintergrundprozess, ohne Ihr Hauptprogramm anzuhalten.

* [**`unittest`**](https://docs.python.org/3/library/unittest.html)  
  **Was es tut:** Das in Python integrierte Framework wird zum Erstellen automatisierter Testsuiten und zum Überprüfen der Codelogik verwendet.
  * **Schlüsselmethoden:**
    * „TestCase.assertEqual()“: Überprüft, ob zwei ausgewertete Werte genau übereinstimmen.
    * „TestCase.assertRaises()“: Überprüft, ob ein bestimmter Codeausschnitt einen bestimmten Fehler auslöst.

> **Branchen-Upgrade:** [`pytest`](https://docs.pytest.org/) – Von Entwicklungsteams bevorzugt, da es grundlegende „assert“-Anweisungen verwendet und viel weniger Setup-Code erfordert.

```python
import logging
import subprocess
import unittest

# --- Logging Example ---
# Configure logs with time, severity level, and custom message format
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logging.info("System boot sequences started.")
logging.error("Failed to connect to primary server node.")

# --- Subprocess Example ---
# Run external shell command and capture its text output
res = subprocess.run(["echo", "Pipeline check active"], capture_output=True, text=True)
print(res.stdout.strip())

# --- Unittest Example ---
class CoreSystemVerificationSuite(unittest.TestCase):
    def test_calculation_assertions(self):
        # Assert value matches target
        self.assertEqual(50 + 50, 100)

    def test_invalid_operation(self):
        # Assert code block raises the correct error
        with self.assertRaises(ZeroDivisionError):
            1 / 0
```


## 2. Visuelle Schnittstellen, Datenbanken und Geheimverwaltung
Erstellen Sie visuelle Anwendungen, speichern Sie Transaktionsdatensätze und schützen Sie strukturelle Sicherheitsschlüssel.

---

### Visuelle Desktop-Layouts („tkinter“ und „tkinter.ttk“)

* [**`tkinter` / `ttk`**](https://docs.python.org/3/library/tkinter.html)[cite: 1]
  **Was es tut:** Die Standard-Python-Schnittstelle zum Erstellen grafischer Benutzeroberflächen (GUIs) mit Fenstern, Textfeldern und Schaltflächen[zitieren: 1].
  * **Schlüsselmethoden:**
    * `tk.Tk()`: Initialisiert das Hauptanwendungsfenster[cite: 1].
    * `Label()`: Zeigt statischen Text oder Bilder an[cite: 1].
    * „Entry()“: Stellt ein einzeiliges Textfeld für Benutzereingaben bereit[cite: 1].
    * „Button()“: Erstellt ein anklickbares Element zum Auslösen von Funktionen[zitieren: 1].
    * `.grid()` / `.pack()`: Geometriemanager, die zum Anordnen von Elementen in Zeilen/Spalten oder Blöcken verwendet werden[cite: 1].
    * `root.mainloop()`: Startet die Ereignisschleife, um das Fenster reaktionsfähig zu halten[cite: 1].

> **Branchen-Upgrades:** 
> * [`CustomTkinter`](https://customtkinter.tomaspernestal.dev/) – Bietet moderne, abgerundete Widgets mit integrierter Unterstützung für den Dunkel-/Hellmodus[zitieren: 1].
> * [`PyQt6`](https://www.riverbankcomputing.com/static/Docs/PyQt6/) – Ein professionelles Toolkit für komplexe, leistungsstarke Desktop-Software für Unternehmen[zitieren: 1].

```python
import tkinter as tk
from tkinter import ttk

# --- GUI Event Example ---
def on_submit():
    # Console feedback for button interaction
    print("Action triggered.")

# Main window setup
root = tk.Tk()
root.title("Portal Hub")

# Label widget
lbl = ttk.Label(root, text="System Framework")
lbl.grid(row=0, column=0, padx=5, pady=5)

# Entry (Input) widget
entry = ttk.Entry(root)
entry.grid(row=1, column=0, padx=5)

# Button widget linked to function
btn = ttk.Button(root, text="Execute", command=on_submit)
btn.grid(row=2, column=0, pady=5)

# Keep window open (commented out for script environments)
# root.mainloop()
```

### Relationales Datenbankmanagement (`sqlite3`)

* [**`sqlite3`**](https://docs.python.org/3/library/sqlite3.html)  
  **Was es tut:** Eine leichte, serverlose relationale Datenbank-Engine, die Daten direkt in einer einzelnen Datei speichert, ohne dass ein separater Server eingerichtet werden muss.
  * **Schlüsselmethoden:**
    * „sqlite3.connect()“: Öffnet eine Verbindungszeile zur Datenbankdatei.
    * „connection.cursor()“: Erzeugt ein Ausführungsobjekt zum Ausführen von SQL-Abfragen.
    * „cursor.execute()“: Sendet unformatierte SQL-Befehle an die Datenbank.
    * „connection.commit()“: Speichert Datenbankänderungen dauerhaft auf der Festplatte.

> **Branchen-Upgrade:** `SQLAlchemy` | [Offizielle Dokumentation](https://www.sqlalchemy.org/) – Ein Object Relational Mapper (ORM), der Datenbanktabellen direkt Python-Klassen zuordnet, sodass Sie Datenbanklogik ohne rohe SQL-Strings schreiben können.

```python
import sqlite3

# Open connection to file database
conn = sqlite3.connect('vault.db')
cursor = conn.cursor()

# Create table schema
cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL
    )
""")

# Insert row into table
cursor.execute("INSERT INTO users (name) VALUES ('Marwa_Abubaker')")

# Save changes and shut down link
conn.commit()
conn.close()
```

### Umweltsicherheitsmanagement (`python-dotenv`)

* [**`python-dotenv`**](https://github.com/theofidry/python-dotenv)  
  **Was es tut:** Sucht nach einer lokalen „.env“-Konfigurationsdatei, um vertrauliche Anmeldeinformationen sicher in Umgebungsvariablen einzuspeisen.
  * **Schlüsselmethoden:**
    * „load_dotenv()“: Analysiert die versteckte „.env“-Datei und stellt ihre Schlüssel-Wert-Paare in den Systemspeicher ein.

> **Kontext:** Entscheidend für die Isolierung privater Anmeldeinformationen wie Datenbankkennwörter oder API-Tokens vom Quellcode, um versehentliche Lecks in Repositorys wie GitHub zu verhindern.

```python
import os
from dotenv import load_dotenv

# --- Dotenv Setup Example ---

# Look for a local .env file and load its key-value pairs
load_dotenv()

# Pull variables from system memory instead of hardcoding them
sms_key = os.environ.get('TWILIO_AUTH_SECRET_TOKEN')
db_user = os.environ.get('DB_USER', 'default_guest')

print("Environment mapped. Secrets isolated from source code.")
```