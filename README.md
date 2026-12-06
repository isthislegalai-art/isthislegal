# IsThisLegal

A static, single-page legal information chatbot hosted with GitHub Pages.

## Deploy to GitHub Pages

1. Push `index.html`, `CNAME`, and this README to the repository's `main` branch.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and the `/ (root)` folder, then save.

## Connect `isthislegal.ai`

Create these DNS records with your domain provider:

- Add four GitHub Pages **A records** for the apex domain `isthislegal.ai`:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- Add a **CNAME record** for `www` pointing to `isthislegalai-art.github.io`.

Then return to **Settings > Pages**, enter `isthislegal.ai` as the custom domain, and enable **Enforce HTTPS**.
