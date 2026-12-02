# VTWEBscrape

# Virginia Tech Faculty Directory Scraper

A Python web scraper that collects faculty information from three Virginia Tech departments, each in a different college, and exports it to one clean CSV.

Built for **BIT 3474** at Virginia Tech's Pamplin College of Business.

---

## What it does

1. **Checks the directories.** Requests each department's faculty directory and prints the HTTP status, so a dead page is caught before scraping starts.
2. **Collects profile links.** Parses every directory with BeautifulSoup and keeps only links to active faculty profiles. URL-path filtering drops emeritus, adjunct and courtesy listings.
3. **Validates each profile.** Requests every profile URL and reports only the links that fail or return something other than `200`.
4. **Extracts the fields.** Pulls name, title, office, email and phone from each profile page. Any field that isn't on the page is written as `Not available` instead of crashing the run.
5. **Exports to CSV.** Writes every record to a single CSV with an auto-incrementing `uniqueID`.

## Departments scraped

| Department | College |
|---|---|
| Business Information Technology (BIT) | Pamplin College of Business |
| Industrial & Systems Engineering (ISE) | College of Engineering |
| Geosciences (GEOS) | College of Science |

All three sites run on the same Virginia Tech web template, so one extraction function works across all of them.

## Output

| Column | Description |
|---|---|
| `uniqueID` | Auto-incrementing row ID |
| `department` | Department name |
| `college` | College the department belongs to |
| `lastName` | Last name |
| `firstName` | First name |
| `title` | Faculty title |
| `officeBuilding` | Building name |
| `officeNumber` | Room number |
| `email` | Email address |
| `phone` | Phone number |

A full run returns about 117 faculty records (36 BIT, 45 ISE, 36 GEOS) as of fall 2026. That count will change as the directories are updated.

## Data-cleaning challenges

Real directory pages are messy. The scraper handles:

- **Inconsistent name formats.** Geosciences lists some names as "Last, First". Honorifics such as "Dr." are removed so they don't end up in the first-name column.
- **Multi-word building names.** Office text is split so names like "Pamplin Hall" stay whole and only the room number goes in `officeNumber`.
- **Missing or empty fields.** Guard clauses fill in `Not available` when a page has no office, phone or other field.
- **Single bad pages.** Targeted exception handling means one broken profile is logged and skipped rather than ending the run. Unexpected bugs still surface instead of being swallowed.

## Tech stack

- Python 3.10
- `requests` for HTTP requests and status checks
- `BeautifulSoup` (bs4) for HTML parsing
- `pandas` for building and exporting the CSV

## How to run

```bash
pip install requests beautifulsoup4 pandas
python <your_script_name>.py
```

The CSV is created in the same folder as the script.

## Responsible scraping

- Sends a descriptive `User-Agent` header that identifies the project.
- Reads only public directory pages.
- Built for educational purposes.

## Possible improvements

- Remove duplicate profile links before validation
- Handle multi-part last names, such as "Van Aken"
- Add a delay between requests to reduce server load

---

**Max Hetz** · B.S. Business Information Technology, Virginia Tech · [LinkedIn](https://linkedin.com/in/max-hetz)
