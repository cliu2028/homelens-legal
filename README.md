# HomeLens Legal & Support Pages (GitHub Pages)

Before publishing:
1. Replace `YOUR_SUPPORT_EMAIL@example.com` in `privacy.html` and `support.html` with your real support email.
2. Push this folder to a public GitHub repository (e.g., `homelens-legal`):
   ```bash
   cd /Users/csliu/Downloads/homelens-legal
   git init && git add . && git commit -m "Add HomeLens privacy policy and support pages"
   git branch -M main
   git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/homelens-legal.git
   git push -u origin main
   ```
3. In GitHub repo **Settings -> Pages**:
   - Source: **Deploy from a branch** (`main` / `/ (root)`)
   - Check **Enforce HTTPS**
4. Verify both URLs return `200 OK`:
   - `https://<YOUR_GITHUB_USERNAME>.github.io/homelens-legal/privacy.html`
   - `https://<YOUR_GITHUB_USERNAME>.github.io/homelens-legal/support.html`
5. Update the `https://homelens.app/privacy` link in `HomelensApp.swift` (and App Store Connect **Privacy Policy URL** / **Support URL**) to match your live GitHub Pages URLs.
