
# ClauseGuard — A2P 10DLC Privacy Policy & Terms of Service Compliance Checker


An automated compliance inspection web application built with **Python 3**, **Django**, **BeautifulSoup4**, **Requests**, and **Bootstrap 5**.

ClauseGuard checks whether a customer's **Privacy Policy (PP)** and **Terms of Service (TOS)** comply with **A2P 10DLC carrier requirements and Twilio registration guidelines**.

---

## Key Features

- **Dual URL Scanning**: Enter a Privacy Policy URL and/or Terms of Service URL.
- **Web Content Retrieval & Parsing**: Fetches pages with `requests` (browser headers, fallback User-Agents, timeouts) and parses clean text, sentences, hyperlinks, and bold `STOP`/`HELP` tags with `BeautifulSoup4`.
- **Automated Rule Engine**: Evaluates configurable rules, assigns `PASS`, `MISSING`, or `NEEDS MANUAL REVIEW`, and extracts verbatim evidence snippets.
- **Audit History & CSV Export**: Stores all scans in SQLite via Django ORM and exports one-click `.csv` audit reports.
- **Built-in Demo Samples**: Test compliant and non-compliant policy pages locally without external URLs.

---

## Quick Start

### 1. Create & Activate Virtual Environment
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 2. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 3. Apply Database Migrations
```powershell
python manage.py migrate
```

### 4. Run the Development Server
```powershell
python manage.py runserver
```
Open `http://127.0.0.1:8000/` in your browser.

---

## Running Tests
```powershell
python manage.py test
```

---

## Project Structure
```text
ClauseGuard/
├── config/
│   ├── settings.py          # Django settings, WhiteNoise & DB config
│   ├── urls.py              # Root URL routing
│   └── wsgi.py
├── checker/
│   ├── models.py            # ScanReport & ComplianceResult models
│   ├── admin.py             # Django Admin configuration
│   ├── fetcher.py           # Requests + BeautifulSoup HTML parser
│   ├── compliance_engine.py # Configurable PP & TOS rule engine
│   ├── views.py             # Dashboard, scan runner, reports & CSV export
│   ├── urls.py              # App URL routing
│   ├── tests.py             # Unit & integration tests
│   └── templates/checker/   # Bootstrap 5 HTML templates
├── requirements.txt
└── manage.py
```

```
*Build with Django, BeautifulSoup4, Requests, and Bootstrap 5.
```


## Contributing
Open a Pull Request from a feature branch or fork to propose changes.