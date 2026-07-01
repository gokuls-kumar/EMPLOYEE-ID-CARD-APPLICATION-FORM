# KJBN Labs – Employee ID Card Application Form

A single, self-contained HTML page that recreates the RAITHU – KJBN Labs Private Limited
Employee ID Card Application Form as a fillable digital form. Employees can enter their
details, upload a passport-size photo, and download a completed copy as a PDF — no
installation, backend, or account required.

## File

- `KJBN_Employee_ID_Form.html` — open this file directly in any modern browser.

## Features

- **Digital fields** for all details on the original paper form:
  Full Name, Employee ID, Designation, Department, Date of Joining, Blood Group,
  Emergency Contact No., and Official Email ID.
- **Photo upload** — click the photo box to attach a passport-size photograph;
  preview shown inline, with a "Remove photo" option.
- **Employee Signature** block with a typed-name signature and date.
- **Form validation** before download:
  - Full Name — required, letters only
  - Employee ID / Designation / Department — required
  - Date of Joining — required, valid date
  - Blood Group — required, must match A+/A-/B+/B-/AB+/AB-/O+/O- format
  - Emergency Contact No. — required, valid 10-digit mobile number
  - Official Email ID — required, valid email format
  - Photo — required upload
  - Employee Signature and Date — required
  - Invalid fields are highlighted in red with an inline message; the first
    invalid field is scrolled into view automatically.
- **Download as PDF** — generates an A4 PDF snapshot of the completed form,
  named `KJBN_ID_Form_<FullName>.pdf`.
- **Clear Form** — resets all fields, the photo, and validation state (with a
  confirmation prompt).
- **Responsive layout** — adapts to mobile screens.
- **Print-friendly** — the toolbar is hidden automatically when printed directly
  from the browser (Ctrl/Cmd+P).

## How to use

1. Open `KJBN_Employee_ID_Form.html` in a web browser (double-click the file,
   or drag it into a browser window).
2. Fill in each field.
3. Click the photo box and select a passport-size photo (JPEG/PNG).
4. Click **Download as PDF**. If any field is missing or invalid, it will be
   highlighted — fix it and click again.
5. The completed form downloads as a PDF, ready to submit.

## Tech notes

- Pure HTML/CSS/JavaScript — no build step, no server, no dependencies to install.
- Uses two CDN libraries loaded at runtime for PDF generation:
  - [html2canvas](https://html2canvas.hertzen.com/) — renders the filled form to an image.
  - [jsPDF](https://github.com/parallax/jsPDF) — assembles the image into an A4 PDF.
- An internet connection is required the first time the page loads these CDN
  scripts (for the Download as PDF feature to work). Filling out the form itself
  works offline once the page has loaded.
- All data stays in the browser; nothing is uploaded or stored anywhere.

## Customization

- To change required-field rules (e.g. phone number format, blood group pattern),
  edit the `validators` object near the top of the `<script>` section.
- To adjust colors, fonts, or layout, edit the CSS variables and rules in the
  `<style>` section (`--navy`, `--red`, `--blue`, etc. control the theme).
