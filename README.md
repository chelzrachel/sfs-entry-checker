# SFS Foundation Entry Checker

Web tool for UTS School of Foundation Studies (SFS) staff to check whether an applicant meets the entry requirements for **Foundation in Arts (FIA)** and **Foundation in Science (FIS)**.

It is a single static page (`index.html`). There is no build step, no server and no database.

## Features

- **Single student:** enter SPM/SPVM, UEC or O-Level results and see the FIA and FIS verdict live, with each requirement ticked or crossed.
- **Batch check:** paste rows from Google Sheets or Excel, or drop a CSV file. Results can be copied back into Sheets.
- **Recommendation:** suggests FIS or FIA, lists exactly what is still missing, and gives next steps (for example SPM Ulangan for Bahasa Melayu, Sejarah or Matematik, or retaking other subjects as a private SPM candidate).
- **Rules and settings:** entry requirements, grade scales and editable subject matching.

## Entry rules applied

| Qualification | FIA | FIS |
|---|---|---|
| SPM / SPVM | Credit (C or better) in 5 subjects | Credit in 5 subjects, including Mathematics and 2 Science subjects |
| UEC | Grade B in 3 subjects and Grade C in English | Grade B in 3 subjects, including Mathematics and 2 Science subjects, and Grade C in English |
| O-Level | Grade C in 5 subjects | Grade C in 5 subjects, including Mathematics and 2 Science subjects |
| Other | Flagged for equivalence review | Flagged for equivalence review |

“Pass SPM” also requires a pass (Grade E or better) in Bahasa Melayu and Sejarah, as KPM requires for the SPM certificate. This can be switched off in the settings.

## SPM subjects (KPM)

SPM subjects use KPM / Lembaga Peperiksaan names and codes, grouped as in the KSSM upper-secondary elective packages (SPI Bil. 6/2019).

- **Mathematics:** Matematik (1449). Matematik Tambahan (3472) can be allowed in the settings.
- **Science (default):** Sains (1511), Fizik (4531), Kimia (4541), Biologi (4551) and Sains Tambahan (4561). Other STEM subjects can be ticked in the settings.

Check the subject codes against the current Lembaga Peperiksaan list before each intake.

## Privacy

All checking happens in the browser. Student data is not sent anywhere. Settings and the last entries are kept only in the user's own browser (localStorage).

## Deploy

### 1. GitHub

1. Create a new repository, for example `sfs-entry-checker`.
2. Upload `index.html` and `README.md` to the root of the repository and commit.

### 2. Vercel

1. In Vercel, choose **Add New → Project** and import the GitHub repository.
2. Use these settings:
   - Framework preset: **Other**
   - Build command: leave empty
   - Output directory: leave empty (the root)
3. Select **Deploy**.

Every new commit to the main branch redeploys the site automatically.

## Updating

Edit `index.html` and commit. Subject lists and grade scales are in the `<script>` near the end of the file:

- `SPM_G`: SPM grade scale
- `KPM`: SPM subject list with codes
- `SCI_GROUPS`: subjects shown in the Science settings
- `DEF`: default settings (Science subjects, Matematik Tambahan, Pass SPM rule, UEC and O-Level lists)
