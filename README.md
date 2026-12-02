# Virginia Tech Faculty Directory Scraper

A Python web scraper that collects faculty information from three Virginia Tech departments, each in a different college, and exports it to one clean CSV.

Built for **BIT 3474** at Virginia Tech's Pamplin College of Business.

---

## What it does

1. **Checks the directories.** Requests each department's faculty directory and prints the HTTP status, so a dead page is caught before scraping starts.
2. **Collects profile links.** Parses each directory with BeautifulSoup and keeps only faculty bio links. URL-path filtering drops emeritus and adjunct listings.
3. **Validates each profile.** Requests every profile URL and flags any link that fails or returns something other than `200`.
4. **Keeps only teaching faculty.** Combines each person's main and additional titles, then keeps only those that include "Professor", "Instructor" or "Lecturer". Every dropped title is printed so a person can check that no teacher was filtered out by mistake.
5. **Extracts the fields.** Pulls name, title, office, email and phone from each profile page. Any field that isn't on the page is written as `Not available`.
6. **Exports to CSV.** Writes every record to `maxhetz_bit3474_exam1.csv` with an auto-incrementing `uniqueID` starting at 1.

## Departments scraped

| Department | College |
|---|---|
| Business Information Technology (BIT) | Pamplin College of Business |
| Industrial & Systems Engineering (ISE) | College of Engineering |
| Geosciences (GEOS) | College of Science |

All three sites use the same Virginia Tech web template, so one `get_field()` helper extracts data from every department.

## Output

| Column | Description |
|---|---|
| `uniqueID` | Auto-incrementing row ID |
| `department` | Department name |
| `college` | College the department belongs to |
| `lastName` | Last name |
| `firstName` | First name |
| `title` | Faculty title, plus any additional role |
| `officeBuilding` | Building name |
| `officeNumber` | Room number |
| `email` | Email address |
| `phone` | Phone number |

The most recent run returned 117 teaching faculty (36 BIT, 45 ISE, 36 GEOS), and all 117 profile links returned `200`. The count will change as the directories are updated.

## Data-cleaning challenges

Real directory pages are messy. The scraper handles:

- **Office text in different formats.** The "Location:" label is removed, and the office is split into building and room whether the page says "Pamplin Hall, Room 1111" or "1111 Pamplin". Multi-word building names stay whole.
- **Faculty with more than one role.** A secondary administrative title is added to the main title rather than replacing it.
- **Missing or empty fields.** If an office, phone number or other field isn't on the page, the CSV gets `Not available` instead of the run crashing.
- **Single bad pages.** If one profile errors out, it is logged and skipped and the rest of the run continues.

## Tech stack

- Python 3
- `requests` for HTTP requests and status checks
- `BeautifulSoup` (bs4) for HTML parsing
- `pandas` for building and exporting the CSV

## How to run

**In Google Colab:** open `mhetz_bit3474_MIDTERM1.ipynb` with the "Open in Colab" badge, then choose **Runtime → Run all**.

**Locally:**

```bash
pip install requests beautifulsoup4 pandas notebook
jupyter notebook mhetz_bit3474_MIDTERM1.ipynb
```

The CSV is created in the same folder as the notebook.

## Responsible scraping

- Sends a `User-Agent` header that names the project and includes a contact email.
- Waits 0.5 seconds between profile requests to keep server load low.
- Reads only public directory pages.

## Possible improvements

- Handle names in "Last, First" order, honorifics such as "Dr.", and multi-part last names such as "Van Aken"
- Catch only specific exception types so real bugs aren't hidden behind the "skip this page" handler
- Remove duplicate profile links before validation

---

**Max Hetz** · B.S. Business Information Technology, Virginia Tech · [LinkedIn](https://linkedin.com/in/max-hetz)
