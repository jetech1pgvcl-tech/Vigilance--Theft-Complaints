# PGVCL Vigilance - Pending Theft Complaint Dashboard

Viewers can only **view** the dashboard, **click a number to see the pending complaints** and **download** the PDF or Excel lists.
They can pick a circle in the **Circle** filter at the top to see only that circle. They cannot upload or change data. Only you (the repository owner) change what everyone sees, by replacing `data.json`.

## Files
| File | Purpose |
|---|---|
| `index.html` | The dashboard (viewer page) |
| `data.json` | The data it shows: every pending complaint (complaint no., circle, name and address, date sent to circle) |
| `admin.html` | Owner tool: reads your two register files and creates `data.json` (works on phone or PC) |

## First-time setup (GitHub Pages)
1. Create a repository on GitHub (e.g. `pgvcl-theft-dashboard`).
2. Upload `index.html`, `data.json` and (optionally) `admin.html` (Add file > Upload files > Commit).
3. Settings > Pages > Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)** > Save.
4. After about a minute the dashboard is at `https://<your-username>.github.io/<repository-name>/`.

## Updating the data each time
1. Open `admin.html` (from your phone/PC, or at `.../admin.html` on your site).
2. Choose **both** files together: the PCNO file and the VCR / P-VCR file. Check the counts shown.
3. Tap **Download data.json**.
4. In the repository: Add file > Upload files > choose the new `data.json` (same name) > Commit.
5. Refresh the dashboard after about a minute.

## How pending is worked out
- A complaint is **pending** when it has been sent to a circle and "Action taken report submitted" is not Y.
- Its month is the month of "Date of sent to circle". If that date is blank, the register's Month column is used.
- Age = months from that month to the latest month that has pending complaints.

## Notes
- GitHub Pages sites are public. Anyone with the link can read the dashboard and `data.json`, which contains names and addresses of suspects. Private-repository Pages needs a paid GitHub plan.
- `admin.html` cannot change anything on the site by itself; it only creates a file on your device. You can keep it on your phone instead of uploading it.
- The register layouts must stay the same (headings such as PCNO / VCR NO / P-VCR NO, Name of Circle, Action taken report, Date of sent to Circle).
- If `data.json` is missing, the dashboard shows the built-in data from the files used to build it.
