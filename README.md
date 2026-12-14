quick steps:
1) download/clone the repo.
2) open chrome(or brave) and go to chrome://extensions
3) enable developer mode in the top right corner.
4) click "Load unpacked" in the top left.
5) select the ext_src folder from the downloaded repo.
6) login to asc.iitb.ac.in. go to grading statistics
7) click the extension icon in the browser toolbar.
8) enter course codes space separated: CS101 MA105 CE102
9) wait for the extension to do its work.
10) use the Copy Table button to paste data into Excel.

# ASC Grade Explorer | IIT Bombay

![GitHub stars](https://img.shields.io/github/stars/himu23/asc_grading_stats_iitb?style=flat)
![GitHub forks](https://img.shields.io/github/forks/himu23/asc_grading_stats_iitb?style=flat)
![License](https://img.shields.io/github/license/himu23/asc_grading_stats_iitb)
![Manifest](https://img.shields.io/badge/Manifest-V3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)

> If you find this extension useful, consider giving the repository a ⭐ and sharing it with your batchmates and juniors.

A browser extension that automates the retrieval of course grading statistics from IIT Bombay's ASC portal.

Enter multiple course codes separated by spaces, and the extension automatically searches previous semesters, extracts the latest available grading distributions and displays them in a single table.

Useful for shortlisting electives, comparing grading distributions and planning course registration.

[Watch Demo](#demo) · [Download Extension](https://github.com/himu23/asc_grading_stats_iitb/archive/refs/heads/main.zip) · [Report an Issue](https://github.com/himu23/asc_grading_stats_iitb/issues)

![ASC Grade Explorer](img.png)

## Quick Steps

1. [Download](https://github.com/himu23/asc_grading_stats_iitb/archive/refs/heads/main.zip) or clone this repository.
2. Extract the ZIP file if you downloaded the repository.
3. Open `chrome://extensions/` in Chrome or in Brave.
4. Enable **Developer mode** in the top-right corner.
5. Click **Load unpacked** in the top-left corner.
6. Select the `ext_src` folder from the downloaded repository.
7. Log in to [ASC IIT Bombay](https://asc.iitb.ac.in/) and navigate to **Grading Statistics**.
8. Click the extension icon in your browser toolbar.
9. Enter your course codes separated by spaces.

   ```text
   CS101 MA105 CE102
   ```

10. Click **Execute Fetch** and keep the extension popup open until the process completes.
11. Click **Copy Table** to paste the results into Excel or Google Sheets.

## Features

| Feature | Description |
|---------|-------------|
| Multiple course lookup | Fetch grading statistics for multiple courses in one go |
| Automatic semester search | Automatically find the latest available grading data |
| Section-wise statistics | View individual grade distributions for each section |
| Combined results table | Compare multiple courses in a single table |
| Spreadsheet support | Copy results directly into Excel or Google Sheets |
| Flexible input | Enter course codes using spaces or newlines |
| Duplicate removal | Automatically remove repeated course codes |
| Case-insensitive input | Automatically convert course codes to uppercase |
| Local execution | Runs within your browser without a separate backend |
| Open source | Freely available under the MIT License |

## Demo
https://github.com/user-attachments/assets/1ed265f9-1a25-4a83-b0b0-8a156da26533

## Installation

### Step 1. Download or clone this repository

#### Option 1. Download ZIP

[Download ZIP](https://github.com/himu23/asc_grading_stats_iitb/archive/refs/heads/main.zip)

1. Click the green **Code** button at the top of this repository.
2. Select **Download ZIP**.
3. Extract the downloaded ZIP file.

#### Option 2. Clone using Git

```bash
git clone https://github.com/himu23/asc_grading_stats_iitb.git
```

### Step 2. Open the extensions page

Enter the appropriate URL in your browser's address bar.

 `chrome://extensions/` 

### Step 3. Enable Developer Mode

Enable the **Developer mode** toggle in the top-right corner.

### Step 4. Load the extension

1. Click **Load unpacked** in the top-left corner.
2. Navigate to the downloaded or cloned repository.
3. Select the `ext_src` folder.
4. Pin **ASC Grade Explorer** to your browser toolbar for easy access.

> Make sure you select the `ext_src` folder containing the `manifest.json` file.

The extension is now ready to use.

## Usage

1. Log in to [ASC IIT Bombay](https://asc.iitb.ac.in/).
2. Navigate to **Grading Statistics**.
3. Open the ASC Grade Explorer extension.
4. Enter your course codes separated by spaces.
5. Click **Execute Fetch**.
6. Keep the extension popup open until the process completes.
7. View the results or click **Copy Table** to copy them into a spreadsheet.

### Supported Input Formats

#### 1. Space-separated course codes (Recommended)

Simply enter multiple course codes separated by spaces.

```text
CS101 MA105 CE102
```

#### 2. One course code per line

Useful when copying a list of courses from a spreadsheet or document.

```text
CS101
MA105
CE102
```

#### 3. Curly braces

The extension also supports individually enclosed course codes.

```text
{CS101}{MA105}{CE102}
```

### Input Handling

Course codes are automatically converted to uppercase, and duplicate entries are removed.

#### Example input

```text
cs101 MA105 ce102 CS101 ma105
```

#### Processed input

```text
CS101 MA105 CE102
```

> Avoid mixing curly-brace and plain-text formats. If valid curly-brace entries are detected, only those entries are processed.

## Understanding the Results

Each course section appears in a separate row.

| Column | Description |
|--------|-------------|
| # | Course number in the processed input list |
| C | Course code |
| Y | Academic year |
| S | Semester |
| Sec | Course section |
| N | Total grades recorded for the section |
| AA, AB, BB, BC, etc. | Number of students receiving each grade |

### Example Output

The following data is taken from the screenshot above.

| Course | Year | Sem | Sec | N | AA | AB | AP | BB | BC | CC | CD | DD | F | FF | FR |
|--------|------|-----|-----|---|----|----|----|----|----|----|----|----|---|----|----|
| CS101 | 2024 | 2 | D1 | 340 | 61 | 64 | 6 | 68 | 51 | 31 | 32 | 27 | 0 | 0 | 0 |
| CS101 | 2024 | 2 | D2 | 326 | 39 | 63 | 2 | 63 | 50 | 36 | 41 | 31 | 0 | 1 | 0 |
| MA105 | 2025 | 1 | D1 | 366 | 11 | 21 | 1 | 38 | 99 | 65 | 63 | 64 | 0 | 2 | 0 |
| MA105 | 2025 | 1 | D2 | 345 | 75 | 41 | 3 | 49 | 68 | 54 | 27 | 25 | 0 | 2 | 0 |

Since each course is searched independently, different courses may have results from different academic years and semesters.

### Available Actions

| Button | Function |
|--------|----------|
| Execute Fetch | Starts fetching grading statistics |
| Copy Table | Copies the complete results table to the clipboard |
| Reset | Clears the input and displayed results |

## How It Works

For each course code, the extension automatically performs the following steps.

1. Opens the grading statistics form on ASC.
2. Starts searching from the current calendar year.
3. Checks Semester 2 followed by Semester 1.
4. Moves to the previous year if grading data is unavailable.
5. Continues searching until it finds a result or reaches 2021.
6. Collects the grading statistics for the course.
7. Moves to the next course.
8. Displays the combined results once all courses have been processed.

The search stops at the first available grading distribution found for each course.

### Example Search Sequence

For a search performed in 2026, the extension checks semesters in the following order.

```text
2026 Semester 2
2026 Semester 1
2025 Semester 2
2025 Semester 1
2024 Semester 2
2024 Semester 1
2023 Semester 2
2023 Semester 1
2022 Semester 2
2022 Semester 1
2021 Semester 2
2021 Semester 1
```

If grading data is found for Semester 1 of 2025, the extension stops searching for that course and proceeds to the next course.

## Technical Details

### Tech Stack

| Technology | Purpose |
|------------|---------|
| JavaScript (Vanilla JS) | Core application logic |
| HTML5 | Extension popup interface |
| CSS3 | Styling and table presentation |
| Chrome Manifest V3 | Browser extension architecture |
| Chrome Scripting API | Script execution within the ASC tab |
| Chrome Runtime API | Communication between extension components |
| Chrome Tabs API | Identifying the active browser tab |
| DOMParser | Parsing extracted HTML |
| Regular Expressions | Input processing and metadata extraction |
| Async/Await and Promises | Asynchronous browser automation |

The extension uses no external JavaScript libraries, frameworks, databases or backend services.

### Architecture

```mermaid
flowchart TD
    A[User enters course codes] --> B[Extension Popup]
    B --> C[Input processing and deduplication]
    C --> D[Background Service Worker]
    D --> E[Chrome Scripting API]
    E --> F[Active ASC Tab]
    F --> G[Automated Form Submission]
    G --> H{Grading data found?}
    H -->|Yes| I[Extract HTML]
    H -->|No| J{More semesters available?}
    J -->|Yes| G
    J -->|No| K[Mark course unavailable]
    I --> L{More courses?}
    K --> L
    L -->|Yes| G
    L -->|No| M[Return results to popup]
    M --> N[Parse and aggregate grade distributions]
    N --> O[Render consolidated table]
    O --> P[Copy to clipboard]
```

### Project Structure

```text
asc_grading_stats_iitb/
│
├── ext_src/
│   ├── assets/
│   │   └── logo.png
│   │
│   ├── core/
│   │   └── service.js
│   │
│   ├── lib/
│   │   └── formatter.js
│   │
│   ├── ui/
│   │   ├── dashboard.html
│   │   └── dashboard.js
│   │
│   └── manifest.json
│
├── demo.mp4
├── img.png
├── LICENSE
└── README.md
```

### Component Responsibilities

| File | Responsibility |
|------|----------------|
| `manifest.json` | Extension configuration, permissions and entry points |
| `core/service.js` | Background service worker and ASC browser automation |
| `lib/formatter.js` | HTML parsing and grade distribution extraction |
| `ui/dashboard.html` | Popup interface and styling |
| `ui/dashboard.js` | Input processing, event handling, result rendering and clipboard operations |
| `assets/logo.png` | Extension icon |

### 1. Input Processing

The popup accepts multiple course codes through a textarea.

Space-separated and newline-separated inputs are processed using a whitespace regular expression.

```javascript
raw.split(/\s+/)
```

The extension also supports curly-brace input through a separate regular expression.

```javascript
const rx = /\{([a-zA-Z0-9\s]+)\}/g;
```

Course codes are normalized and deduplicated using JavaScript's `Set` object.

```javascript
const unique = [
    ...new Set(targets.map(x => x.toUpperCase()))
];
```

The processed course codes are sent to the background service worker using `chrome.runtime.sendMessage()`.

### 2. Background Service Worker

The background service worker receives the course list and identifies the active browser tab using `chrome.tabs.query()`.

It then injects the extraction function into the active ASC tab through the Chrome Scripting API.

```javascript
chrome.scripting.executeScript({
    target: { tabId: t_id },
    func: payload_script,
    args: [codes]
});
```

This allows the extension to interact with the ASC portal using the user's existing authenticated browser session.

### 3. Browser Automation

The ASC portal uses a frame-based interface.

The extension interacts with two frames.

| Frame | Purpose |
|-------|---------|
| `leftPage` | Navigation menu |
| `rightPage` | Grading statistics form and results |

The automation script locates the grading statistics link, opens the form, populates the required fields and submits it programmatically.

It uses DOM polling to wait for page elements to become available.

The implementation includes a two-second delay before each form submission.

### 4. Automatic Semester Search

The extension searches academic years in descending order, checking Semester 2 followed by Semester 1.

#### Simplified pseudocode

```python
for course in courses:
    for year in range(current_year, 2020, -1):
        for semester in [2, 1]:

            result = fetch_grading_stats(
                course, year, semester
            )

            if result:
                save(result)
                break

        if result:
            break
```

Once a valid grading distribution is found, the extension stops searching for that course and proceeds to the next one.

#### Search Complexity

Let `C` represent the number of unique courses and `Y` represent the number of academic years searched.

The maximum number of grading form submissions is given by the following expression.

```text
2 × C × Y
```

| Case | Complexity |
|------|------------|
| Best case | O(C) |
| Worst case | O(C × Y) |

Courses are processed sequentially. Actual execution time depends on ASC response times and the number of semesters searched.

### 5. HTML Parsing and Data Extraction

The extracted HTML is processed using the browser's native `DOMParser`.

```javascript
const dom_nodes = new DOMParser()
    .parseFromString(raw_html, 'text/html');
```

The parser extracts the following information.

- Academic year
- Semester
- Course metadata
- Section identifiers
- Individual grade counts
- Total grades per section

The extension dynamically identifies grade categories present in the returned tables and combines them with its predefined grade columns.

The `II` grade is currently excluded from the displayed grade columns.

### 6. Result Aggregation and Export

The extracted data is converted into a consolidated HTML table.

Each section is represented as a separate row, with grade categories represented as columns.

The **Copy Table** feature copies the rendered table to the clipboard, allowing users to paste it into spreadsheet applications for further analysis.

## Permissions and Privacy

### Required Permissions

The extension declares the following permissions in its manifest.

| Permission | Purpose |
|------------|---------|
| `scripting` | Executes the automation script within the ASC tab |
| `storage` | Declared in the manifest and currently unused |
| `https://asc.iitb.ac.in/*` | Allows interaction with the ASC portal |

### Privacy

- Uses your existing ASC login session.
- Does not ask for or store your ASC password.
- Processes grading statistics locally within your browser.
- Does not transmit extracted grading data to third-party servers.
- Does not use analytics or tracking services.
- Does not require a separate account or backend server.

The complete source code is available for inspection.

## Limitations

- Requires an active ASC login session.
- Searches academic years from the current calendar year back to 2021.
- Checks Semester 1 and Semester 2 only.
- Retrieves the first available grading distribution found for each course.
- Processes courses sequentially, which may take time for large input lists.
- Depends on the existing HTML structure of the ASC portal.
- Changes to the ASC website may affect functionality.
- The `II` grade is currently excluded from displayed grade columns.
- Closing the popup during execution can cause the displayed results to be lost.

## Troubleshooting

### The extension is not fetching results

- Make sure you are logged in to ASC.
- Navigate to the Grading Statistics page.
- Refresh the ASC tab and try again.
- Keep the extension popup open while fetching results.

### A course shows a dash and zero values

The extension could not retrieve grading data for that course.

Check the course code and verify its availability on ASC. A missing result does not necessarily mean that the course was never offered.

### The extension is taking too long

The extension searches semesters sequentially and waits between requests.

Courses that were last offered several years ago may take longer to retrieve.

### Some course codes are being ignored

Make sure your course codes are separated by spaces or newlines.

```text
CS101 MA105 CE102
```

Avoid mixing plain-text and curly-brace formats.

### The extension is not visible in the toolbar

1. Click the extensions icon in your browser toolbar.
2. Find **ASC Grade Explorer**.
3. Click the pin icon next to the extension.

### Failed to load extension

- Make sure you have extracted the downloaded ZIP file.
- Make sure Developer mode is enabled.
- Select the `ext_src` folder containing `manifest.json`.
- Avoid selecting the entire repository folder.

## Development

No dependency installation or build process is required.

### Clone the repository

```bash
git clone https://github.com/himu23/asc_grading_stats_iitb.git
cd asc_grading_stats_iitb
```

### Run locally

1. Open the repository in your preferred code editor.
2. Load the `ext_src` folder as an unpacked extension.
3. Make changes inside `ext_src`.
4. Open `chrome://extensions/`.
5. Click the reload button for ASC Grade Explorer.
6. Refresh the ASC tab and test your changes.

## Contributing

Bug reports, feature suggestions and pull requests are welcome.

If you encounter an issue, please include the following information.

- Browser name and version
- Course code used
- Steps to reproduce the issue
- Expected and actual behaviour
- Relevant screenshots with personal information removed

[Open an Issue](https://github.com/himu23/asc_grading_stats_iitb/issues)

## Disclaimer

This is an independent, student-built project and is not officially affiliated with or endorsed by IIT Bombay.

All grading statistics are retrieved from the ASC portal. Please use the extension responsibly and comply with applicable institute policies.

Past grading distributions do not guarantee future grading patterns.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## Author

Developed by [Himanshu Shete](https://github.com/himu23)

Civil Engineering | IIT Bombay
