# Sidera legal pages

Public copies of the privacy policy and the account deletion page, linked from the Google Play listing:

- Privacy policy: https://alvail.github.io/sidera-legal/
- Account and data deletion: https://alvail.github.io/sidera-legal/delete-account.html

Both are generated from the policy shown in the app (`app/frontend/src/legal/privacyPolicy.js`, which also holds
`CONTACT_EMAIL`). Edit that file, never the HTML.

## Update the pages

Run these commands from the repo root in Git Bash:

```bash
node app/scripts/build_legal_pages.js
tmp=$(mktemp -d)
git clone https://github.com/alvail/sidera-legal.git "$tmp"
cp -r app/public/legal/. "$tmp"
git -C "$tmp" add -A
git -C "$tmp" commit -m "Update legal pages"
git -C "$tmp" push origin HEAD:main
rm -rf "$tmp"
```

GitHub Pages republishes within about a minute.

## One-time GitHub Pages setup

1. The repository `alvail/sidera-legal` must be **public**, because Pages is free only for public repositories.
2. On GitHub, open the repository's **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to `main` and the folder to `/ (root)`, then **Save**.
4. After a minute, the page shows "Your site is live at https://alvail.github.io/sidera-legal/". Open both links above to check them.

## Google Play Console

- **Policy > App content > Privacy policy**: `https://alvail.github.io/sidera-legal/`
- **Policy > App content > Data safety**, account deletion URL: `https://alvail.github.io/sidera-legal/delete-account.html`
- Same section, optional URL for deleting some data only: the same deletion page, which also covers partial deletion.
- **Store settings > Store listing contact details**: email `alex.sifel@gmail.com`
