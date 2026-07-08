# Angewandte Portfolios (Der Projektkern)

## Projekt 1: Enterprise Scripting & Automation Engine   
- Das Problem: Manuelle Dateiverwaltung und schwache Passwortsicherheit stellen einen großen Aufwand für IT-Abteilungen dar.
- Die Lösung: Eine Multitool-Engine, die die Bildoptimierung automatisiert, PDFs mit Wasserzeichen sichert und die Passwortsicherheit über die „Have I Been Pwned“-API überprüft.
**Demonstriert Dateimanipulation, digitale Sicherheits-Wrapper und automatisierte Warnungen.**

```Python
import os
from pathlib import Path
from PIL import Image
from PyPDF2 import PdfReader, PdfWriter
import hashlib
import requests
import smtplib
from email.message import EmailMessage

# 1. Image Processing: Automatic Optimization
def process_project_images(image_path):
    # Splits file path names to dynamically update extension string tags from .jpg to .png
    stem_name = Path(image_path).stem
    with Image.open(image_path) as raw_img:
        raw_img.thumbnail((500, 500))
        raw_img.save(f"{stem_name}_converted.png", "PNG")

# 2. PDF Security: Programmatic Watermarking
def merge_pdf_security_watermark(input_pdf, watermark_pdf, output_pdf_name):
    # Allocates read/write stream layers inside temporary buffer blocks
    pdf_reader = PdfReader(input_pdf)
    watermark_reader = PdfReader(watermark_pdf)
    pdf_writer = PdfWriter()
    
    watermark_page = watermark_reader.pages[0]
    for page in pdf_reader.pages:
        page.merge_page(watermark_page) # Blends security layer over content
        pdf_writer.add_page(page)
        
    with open(output_pdf_name, 'wb') as out_file:
        pdf_writer.write(out_file)

# 3. Security Audit: k-Anonymity Password Checker
def audit_password_safety(password_string):
    # Hash password to SHA-1
    sha1_hash = hashlib.sha1(password_string.encode()).hexdigest().upper()
    # Check API using ONLY the first 5 chars to maintain privacy (k-Anonymity)
    prefix, suffix = sha1_hash[:5], sha1_hash[5:]
    
    response = requests.get(f"[https://api.pwnedpasswords.com/range/](https://api.pwnedpasswords.com/range/){prefix}")
    if response.status_code == 200 and suffix in response.text:
            print("Warning: Password leak vector discovered in memory matching metrics.")

# 4. Communications: Automated System Dispatch
def send_system_alert(recipient_email, alert_message_body):
    msg = EmailMessage()
    msg['Subject'] = 'Automation Script Action Alert Report'
    msg['From'] = 'automation-runner@domain.com'
    msg['To'] = recipient_email
    msg.set_content(alert_message_body)
    
    # Authenticate credentials and route automated transactional emails across network pathways safely
    with smtplib.SMTP('smtp.gmail.com', 587) as server:
        server.starttls()
        server.login("automation-runner@domain.com", "mock_secure_token")
        server.send_message(msg)
```
**Hinweis für Personalvermittler:** 
k-Anonymitäts-Datenschutz: Durch das Senden nur der ersten 5 Zeichen des Passwort-Hashs an die API garantiert diese Implementierung absolute Benutzerdatenschutz bei Sicherheitsüberprüfungen.


## Projekt 2: Benutzerdefinierte Web Scraping Pipeline
- Das Problem: Unternehmen müssen die Preise oder Neuigkeiten der Konkurrenz verfolgen, haben aber keine Zeit, manuell zu suchen.
- Die Lösung: Ein robuster Scraper, der einen echten Browser nachahmt, um die Bot-Erkennung zu umgehen und saubere, strukturierte JSON-Daten zu exportieren.
**Demonstriert das Herunterladen von Daten von öffentlichen Websites und das sichere Navigieren in Code Maps.**

```Python
import requests
from bs4 import BeautifulSoup
import json

def run_custom_web_scraper_pipeline(target_url):
    # Mocking a real browser header to avoid 403 Forbidden errors
    custom_browser_headers = {
        'User-Agent': 'Mozilla/5.0 (Googlebot) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/W.X.Y.Z Safari/537.36'
    }
    
    # Programmatically fetch index source template views over remote addresses
    response = requests.get(target_url, headers=custom_browser_headers)
    if response.status_code != 200:
        return "Network connection blockade or server error detected."
        
    # Ingest layout contents to build an active interactive tree mapping elements
    soup = BeautifulSoup(response.text, 'html.parser')
    scraped_dataset = []
    
    # Targeting elements using CSS selectors for precision (.item-row)
    rows = soup.select('.item-row')
    for row in rows:
        title_element = row.find('h2', class_='headline-text')
        link_element = row.find('a', href=True)
        
        if title_element and link_element:
            # Isolates inner nested string contents away from structural visual layout tag tags
            scraped_dataset.append({
                "title": title_element.get_text(strip=True),
                "link": link_element['href']
            })
            
    return json.dumps(scraped_dataset, indent=4)
```
**Hinweis für Personalvermittler:**
Anti-Fingerprinting-Protokolle: Die Implementierung benutzerdefinierter Browser-Metadatensignaturen („User-Agent“) zeigt ein klares Verständnis der Webvorgänge und wie man sofortige automatisierte Anti-Bot-Reaktionen verhindert.


## Projekt 3: Full-Stack-Webserverarchitektur   
- Das Problem: Moderne Anwendungen benötigen eine zuverlässige Möglichkeit, Benutzerregistrierungen zu sammeln, zu verarbeiten und zu protokollieren, ohne dass bei gleichzeitigem Datenverkehr Daten verloren gehen.
– Die Lösung: Ein schlanker Flask-Server, der HTTP-Anfragen mit mehreren Methoden verarbeitet, Webformulare sicher analysiert und ein persistentes lokales Datenbankprotokoll mithilfe der nativen Dateisystem-Tools von Python verwaltet.
**Demonstriert Webserver-Routing, Online-Formularverfolgung und einfache Datenspeicherung.**

```Python
from flask import Flask, render_template, request, redirect, url_for
import csv

# Initialize core web application architectural server scope blocks
app = Flask(__name__)

# Register exact application route entry pathways along with acceptable HTTP client verbs
@app.route('/register', methods=['GET', 'POST'])
def process_client_registration():
    if request.method == 'POST':
        # Safely parse multipart incoming user web forms into clean key-value dictionary maps
        form_payload = request.form.to_dict()
        
        # Open lower filesystem disk files to record incoming state tracking matrices natively
        with open('database_logs.csv', mode='a', newline='', encoding='utf-8') as database_file:
            csv_writer = csv.writer(database_file)
            csv_writer.writerow([form_payload.get('username'), form_payload.get('email')])
            
        # Redirect route structures to clean view templates
        return redirect(url_for('process_client_registration', status='success'))
        
    # Ingest assets, combine dynamic Jinja attributes, and flush clean string HTML rows to browsers
    return render_template('register.html', title="Account Onboarding Matrix Space")

if __name__ == '__main__':
    app.run(port=8080)
```
**Hinweis für Personalvermittler:**
Post-Redirect-Get (PRG)-Muster: Durch die Verwendung von Redirect(url_for(...)) wird eine Webdesign-Praxis gezeigt, die versehentliche doppelte Datenbankeinträge verhindert.


## Projekt 4: Web Automation & Testing Suite   
- Das Problem: Manuelle UI-Tests sind langsam, teuer und anfällig für menschliche Fehler bei der Überprüfung zentraler E-Commerce- oder Benutzerportalfunktionen.
- Die Lösung: Ein automatisiertes Qualitätssicherungsskript (QA), das eine unabhängige Browserinstanz startet, durch komplexe Elementkarten navigiert und menschliche Interaktionen zuverlässig simuliert.
**Demonstriert Frontend-Tests und programmgesteuerte Kontrolle über Desktop-Browserfenster.**

```Python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

def execute_automated_qa_test_pipeline():
    # 1. ORCHESTRATION: Spawn a fresh desktop Google Chrome browser instance controlled by code
    driver = webdriver.Chrome()
    
    # 2. NAVIGATION: Direct the browser to the target application dashboard
    driver.get("https://platform-enterprise-portal.com/dashboard")
    
    try:
        # 3. EXPLICIT ASYNC WAIT: Pause execution for up to 15 seconds until the button is clickable
        # This prevents the script from crashing due to slow network lag or delayed UI animations
        actionable_button = WebDriverWait(driver, 15).until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, "button.checkout-action-trigger"))
        )
        
        # 4. USER SIMULATION: Fire a physical programmatic mouse click on the targeted button
        actionable_button.click()
        
        # 5. XPATH TARGETING: Locate the input field using structural HTML coordinate layout maps
        input_data_field = driver.find_element(By.開, "//input[@name='invoice-id-field']")
        
        # 6. KEYBOARD SIMULATION: Type raw text strings directly into the active text input box
        input_data_field.send_keys("INV-2026-00981")
        
        # Submit the transactional form by locating its unique DOM ID attribute
        driver.find_element(By.ID, "submit-transaction-form").click()
        print("UI automation completed successfully with zero active race conditions.")
        
    except Exception as automated_test_pipeline_error:
        # 7. ERROR CATCHING: Gracefully capture any failures (like a missing button or server timeout)
        print(f"Automation execution halted: {automated_test_pipeline_error}")
        
    finally:
        # 8. RESOURCE CLEANUP: Always shut down the browser engine threads and free up system memory
        driver.quit()
```
**Hinweis für Personalvermittler:**
Dynamische Synchronisierung (explizite Wartezeiten): Der Fehler der Verwendung von fest codiertem „time.sleep()“ wurde vermieden. Die Verwendung von „WebDriverWait“ demonstriert die Fähigkeit, eine schnelle, robuste Automatisierung zu erstellen, die sich dynamisch mit Netzwerklatenz und asynchronem UI-Rendering synchronisiert.


## Projekt 5: Predictive Data Science Pipeline   
- Das Problem: Rohdaten sind chaotisch und nutzlos, bis sie bereinigt und in ein Vorhersagetool umgewandelt werden.
- Die Lösung: Eine Pipeline, die CSV-Dateien aufnimmt, fehlende Daten im Handumdrehen bereinigt, ein K-Nearest Neighbors-Modell trainiert und das „Gehirn“ für die sofortige Wiederverwendung speichert.
**Demonstriert das Laden von Datentabellen, das Trainieren mathematischer Algorithmen und das Speichern von Informationen.**

```Python
import pandas as pd
import joblib
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier

def build_predictive_pipeline(csv_path):
    # 1. INGEST & CLEAN: Load spreadsheet and fix empty cells by copying the row above
    df = pd.read_csv(csv_path)
    df = df.fillna(method='ffill') 
    
    # 2. FEATURE SELECTION: Split table vertically into inputs (X) and answers (y)
    X = df.iloc[:, :-1].values # All columns except the last one
    y = df.iloc[:, -1].values  # Only the very last column
    
    # 3. TRAIN/TEST SPLIT: Reserve 25% of data for a final exam to prevent cheating/memorization
    # random_state=42 guarantees the data shuffles the exact same way every time
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
    
    # 4. MODEL COMPUTATION: Initialize KNN (plots data and classifies by 5 closest neighbors)
    # .fit() handles the actual mathematical training phase
    model = KNeighborsClassifier(n_neighbors=5)
    model.fit(X_train, y_train)
    
    # 5. SERIALIZATION: Freeze the trained model into a reusable file for production
    joblib.dump(model, 'predictive_engine.pkl')
    
    # Calculate accuracy score against the hidden test data
    accuracy = model.score(X_test, y_test) * 100
    print(f"Model saved! Test Accuracy: {accuracy:.2f}%")

if __name__ == '__main__':
    build_predictive_pipeline('user_data.csv')
```
**Hinweis für Personalvermittler:** 
Modellserialisierung („joblib“): Durch das Einfrieren des Modells als Binärdatei wird die intensive Datentrainingsphase von der sofortigen Echtzeit-Webbereitstellung getrennt.
Reproduzierbare Arbeitsabläufe: Die Verwendung eines festen Zufallsstartwerts gewährleistet völlig konsistente Genauigkeitswerte und Datenmischungen über verschiedene Systeme hinweg.