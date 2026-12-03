# Pilgrim Preceptors · Region Hellas — combined site

One repository with every Region Hellas web tool:

| Path | What it is | Original source |
| --- | --- | --- |
| [`index.html`](index.html) + [`assets/`](assets/) | Region Hellas site: Home, Banners, Calendar, Secretariat entry. The menu also links to the Constitutions and the Membership Application. | webappngdsib/Masonic-Order-of-Pilgrim-Preceptors |
| [`constitution/`](constitution/) | Constitutions & Regulations 2026: all 46 rules and both appendices, search, topic index, with the original PDF (`constitutions-2026.pdf`, which remains authoritative). Opens with the access-code screen. | webappibds/Pilgrim-Preceptors-Constitution |
| [`Pilgrim_Preceptors_Membership_Application.html`](Pilgrim_Preceptors_Membership_Application.html) + [`google-apps-script/`](google-apps-script/) | Membership Application form (print/PDF, ADMIN, Google Sheet sync) | this repository |
| [`secretariat/`](secretariat/) | Reserved for the Secretariat portal code (now hosted on ChatGPT Sites) | pilgrim-preceptors-hellas-secretariat.dskiad.chatgpt.site |

Everything is static HTML. Open `index.html` in a browser, or publish with GitHub Pages:
**Settings → Pages → Source: GitHub Actions**. The workflow in `.github/workflows/pages.yml` deploys on every push to `main`.

## Membership Application: connecting the Google Sheet

The sheet *Pilgrim Preceptors – Membership Applications* is in the owner's Google Drive.
To have every saved application written into it:

1. Open the sheet → **Extensions → Apps Script**.
2. Replace the contents of `Code.gs` with [`google-apps-script/Code.gs`](google-apps-script/Code.gs) and save.
3. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**. Authorise when asked.
4. Copy the web app URL and paste it into `SHEET_SCRIPT_URL` near the top of the script in `Pilgrim_Preceptors_Membership_Application.html`.

After that, **Save application** sends the entry to the sheet, and **Send all to Google Sheet** (in ADMIN) sends everything saved on that device.
