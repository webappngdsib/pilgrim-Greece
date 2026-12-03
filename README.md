# Pilgrim Preceptors · Region Hellas — combined site

One repository with every Region Hellas web tool:

| Path | What it is | Original source |
| --- | --- | --- |
| [`index.html`](index.html) + [`assets/`](assets/) | Region Hellas site. Main menu: Home, Invitation (personal founding-member invitation, Greek/English), Banners, Calendar, Secretariat, Official website. The **Secretariat** page gathers everything else: Secretariat portal, Accepted replies, Personal invitation, New member application, Constitutions 2026 (site and PDF), Calendar and Banners. | webappngdsib/Masonic-Order-of-Pilgrim-Preceptors |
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

## Secretariat: Accepted replies

**Γραμματεία → ✔ Αποδεκτές απαντήσεις** (`#accepted-replies`) lists every invitation reply you have marked as accepted in Gmail, with search, a preview of each email, an *Open in Gmail* link and a CSV download. It asks for the access code (1966), and the code is checked by Google's side before any email is returned.

To mark a reply as accepted, put the Gmail label **Accepted replies** on it.

Connecting it (once):

1. Signed in with the Gmail account that receives the replies, create a new project at https://script.google.com and paste [`google-apps-script/AcceptedReplies.gs`](google-apps-script/AcceptedReplies.gs).
2. **Project Settings → Script Properties**: add `ACCESS_CODE` = `1966`.
3. Run **setup** once and allow Gmail access.
4. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**.
5. Paste the web app URL into `REPLIES_SCRIPT_URL` near the end of `index.html`.
