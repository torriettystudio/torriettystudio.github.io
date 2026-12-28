# Torrietty Studio — Official Website (GitHub Pages)

Ready-to-deploy static website for **Torrietty Studio** with:
- `index.html` — Studio landing page (Apps & Games, What We Make, Support & Contact)
- `privacy-policy.html` — Store-compliant Privacy Policy (Google Play, Google AdMob, Huawei AppGallery, Huawei Ads Kit, CSE Reviewer 2027)
- `app-ads.txt` — Root ads verification file for Google AdMob & Huawei Ads
- `styles.css` — Modern responsive dark theme

## How to Publish Free on GitHub Pages (3 Minutes)

1. Go to [GitHub](https://github.com) and sign in (or create an account, e.g., username `torriettystudio`).
2. Click **New repository**:
   - **Repository name:** `<your-github-username>.github.io` (for example, `torriettystudio.github.io`)
   - **Visibility:** `Public`
   - Click **Create repository**.
3. Click **uploading an existing file** and drag-and-drop all files inside this folder (`index.html`, `privacy-policy.html`, `styles.css`, `app-ads.txt`) into the repository, then click **Commit changes**.
4. Go to **Settings -> Pages**:
   - Under **Build and deployment -> Source**, choose **Deploy from a branch**.
   - Select **Branch: `main`**, folder **`/ (root)`**, and click **Save**.
5. Wait 1–2 minutes. Your live URLs will be:
   - **Studio Website (Developer Website):** `https://<your-github-username>.github.io/`
   - **Privacy Policy URL (Google Play & Huawei AppGallery):** `https://<your-github-username>.github.io/privacy-policy.html`
   - **AdMob Verification:** `https://<your-github-username>.github.io/app-ads.txt`

## When You Activate Google AdMob
Open `app-ads.txt` in your GitHub repository, click the pencil (Edit) icon, paste your exact AdMob publisher line (e.g., `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`), and commit!
