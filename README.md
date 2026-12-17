# Utexo Content Board: admin

Files: index.html (the admin page), vercel.json (asks search engines not to index it).

## Deploy on Vercel
1. Create a SEPARATE GitHub repository and upload these files to its root.
2. On vercel.com choose Add New, Project, import it. Framework Preset: Other. Deploy.

## Connect it to the public site
1. On GitHub: Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token.
2. Repository access: Only select repositories, and pick the PUBLIC leaderboard repo (not this admin repo).
3. Permissions: Contents, Read and write.
4. Open the admin site, go to Connect GitHub, enter owner/public-leaderboard-repo and the token, Save connection, then Load from GitHub.

The token is kept only in your browser. Without it nobody can publish, even if they find the admin URL.
