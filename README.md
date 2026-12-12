# PGVCL Vigilance - Theft Complaint Dashboard

Viewers can only **view** the dashboard and **download the PDF**. They cannot upload or change data.
Only you (the repository owner) can change what everyone sees, by replacing `data.json`.

## Files
| File | Purpose |
|---|---|
| `index.html` | The dashboard (viewer page) |
| `data.json` | The data it shows (generated from Pending_Complaints.xlsx) |
| `admin.html` | Owner tool: turns a new Excel file into `data.json` (works on phone or PC) |

## First-time setup (GitHub Pages)
1. Create a repository on GitHub (e.g. `pgvcl-theft-dashboard`).
2. Upload `index.html`, `data.json` and (optionally) `admin.html` (Add file > Upload files > Commit).
3. Settings > Pages > Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)** > Save.
4. After about a minute the dashboard is at `https://<your-username>.github.io/<repository-name>/`.

## Updating the data each time
1. Open `admin.html` (from your phone/PC, or at `.../admin.html` on your site).
2. Choose the new Excel file, check the totals, tap **Download data.json**.
3. In the repository: Add file > Upload files > choose the new `data.json` (same name) > Commit.
4. Refresh the dashboard after about a minute.

## Notes
- GitHub Pages sites are public. Anyone with the link can read the dashboard and `data.json`. Private-repository Pages needs a paid GitHub plan.
- `admin.html` cannot change anything on the site by itself; it only creates a file on your device. You can keep it on your phone instead of uploading it.
- The Excel layout must stay the same (PCNO, VCR and P-VCR tables with "Sr No." headers). The General & VIP table is skipped.
- If `data.json` is missing, the dashboard shows the built-in data from December 2026.
