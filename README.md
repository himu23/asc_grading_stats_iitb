quick steps:
1) download/clone the repo.
2) open chrome(or brave) and go to chrome://extensions
3) enable developer mode in the top right corner.
4) click "Load unpacked" in the top left.
5) select the ext_src folder from the downloaded repo.
6) login to asc.iitb.ac.in. go to grading statistics
7) click the extension icon in the browser toolbar.
8) enter course codes in this format {CS101}{MA105}{CE102}.
9) wait for the extension to do its work.
10) use the Copy Table button to paste data into Excel.

# ASC Grade Explorer | IIT Bombay

A browser extension that helps IIT Bombay students fetch and compare grading statistics for multiple courses directly from ASC.

Enter a list of course codes, and the extension automatically searches previous semesters for the latest available grading data and presents everything in a single table.

Useful for shortlisting electives, comparing grading distributions and planning course registration.

![ASC Grade Explorer Screenshot](img.png)

## Features

- **Multiple course lookup** : Fetch grading statistics for multiple courses in one go.
- **Automatic semester search** : Find the latest available grading data without manually switching years and semesters.
- **Section-wise results** : View grade distributions separately for each section.
- **Combined results table** : Compare multiple courses in one place.
- **Copy to spreadsheet** : Copy the entire table into Excel or Google Sheets.
- **Duplicate removal** : Repeated course codes are automatically removed.

## Demo

[Watch the demo video](demo.mp4)

## Installation

The extension can be installed manually on Google Chrome or Brave.

### 1. Download the extension

[Download ZIP](https://github.com/himu23/asc_grading_stats_iitb/archive/refs/heads/main.zip)

Extract the downloaded ZIP file.

Alternatively, clone the repository using Git.

```bash
git clone https://github.com/himu23/asc_grading_stats_iitb.git
```

### 2. Open the extensions page

Enter the appropriate URL in your browser's address bar.

| Browser | URL |
|---------|-----|
| Google Chrome | `chrome://extensions/` |
| Brave | `brave://extensions/` |

### 3. Load the extension

1. Enable **Developer mode** in the top-right corner.
2. Click **Load unpacked**.
3. Select the `ext_src` folder inside the downloaded repository.
4. Pin **ASC Grade Explorer** to your browser toolbar for easy access.

You're all set!

## How to Use

1. Log in to [ASC IIT Bombay](https://asc.iitb.ac.in/).
2. Navigate to **Grading Statistics**.
3. Click the ASC Grade Explorer extension icon.
4. Enter the course codes you want to look up.
5. Click **Execute Fetch**.
6. Keep the extension popup open and wait for the results.
7. Click **Copy Table** to copy the results into Excel or Google Sheets.

### Example Input

You can enter multiple course codes using curly braces.

```text
{CS101}{MA105}{CE102}
```

You can also separate course codes using spaces.

```text
CS101 MA105 CE102
```

Or enter one course code per line.

```text
CS101
MA105
CE102
```

Course codes are automatically converted to uppercase, and duplicates are removed.

## How It Works

For each course code, the extension automatically performs the following steps.

1. Opens the grading statistics form on ASC.
2. Starts searching from the current year.
3. Checks Semester 2 followed by Semester 1.
4. Moves to the previous year if grading data is unavailable.
5. Continues searching until it finds a result or reaches 2021.
6. Extracts the section-wise grade distribution.
7. Adds the results to a combined table.

The extension retrieves the latest available grading distribution it finds for each course.

## Understanding the Results

| Column | Description |
|--------|-------------|
| # | Course number in the input list |
| C | Course code |
| Y | Academic year |
| S | Semester |
| Sec | Course section |
| N | Total grades recorded for the section |
| AA, AB, BB, BC, etc. | Number of students receiving each grade |

Each section appears in a separate row.

### Example Output

The following example is taken from the screenshot above.

| Course | Year | Sem | Section | Total | AA | AB | AP | BB | BC | CC | CD | DD | F | FF | FR |
|--------|------|-----|---------|-------|----|----|----|----|----|----|----|----|---|----|----|
| CS101 | 2024 | 2 | D1 | 340 | 61 | 64 | 6 | 68 | 51 | 31 | 32 | 27 | 0 | 0 | 0 |
| CS101 | 2024 | 2 | D2 | 326 | 39 | 63 | 2 | 63 | 50 | 36 | 41 | 31 | 0 | 1 | 0 |
| MA105 | 2025 | 1 | D1 | 366 | 11 | 21 | 1 | 38 | 99 | 65 | 63 | 64 | 0 | 2 | 0 |
| MA105 | 2025 | 1 | D2 | 345 | 75 | 41 | 3 | 49 | 68 | 54 | 27 | 25 | 0 | 2 | 0 |

## Privacy and Permissions

- Uses your existing ASC login session.
- Does not ask for or store your ASC password.
- Processes grading statistics within your browser.
- Does not send grading data to any external server.
- Requires website access only to `asc.iitb.ac.in`.

You can inspect the complete source code in this repository.

## Limitations

- Requires an active ASC login session.
- Searches academic years from the current year back to 2021.
- Checks Semester 1 and Semester 2 only.
- Retrieves one latest available offering per course.
- Fetching multiple courses may take some time.
- Changes to the ASC website may affect functionality.
- The extension currently excludes the II grade from the displayed grade columns.

## Troubleshooting

### The extension is not fetching results

- Make sure you are logged in to ASC.
- Open the Grading Statistics page.
- Refresh the ASC tab and try again.
- Keep the extension popup open while fetching results.

### A course shows a dash and zero values

The extension could not retrieve grading data for that course.

Check the course code and verify its availability on ASC. A missing result does not necessarily mean that the course was never offered.

### The extension is taking too long

The extension searches semesters sequentially and waits between requests.

Courses that were last offered several years ago may take longer to retrieve.

## Contributing

Found a bug or have a feature suggestion?

Feel free to [open an issue](https://github.com/himu23/asc_grading_stats_iitb/issues) or submit a pull request.

## Disclaimer

This is an independent, student-built project and is not officially affiliated with or endorsed by IIT Bombay.

All grading statistics are retrieved from ASC. Please use the extension responsibly and verify important information directly on ASC.

Past grading distributions do not guarantee future grading patterns.

## Author

Built by [Himanshu Shete](https://github.com/himu23)

If you find this extension useful, consider giving the repository a ⭐ and sharing it with your batchmates and juniors.
