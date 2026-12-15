# Creditdation classes

One static page that lists the live Creditdation classes and links each one to the Teachable school. Open `index.html` in a browser. There is no build step.

The list was taken from https://creditdation.teachable.com/l/products on December 15, 2026. Prices and links on the page are the ones shown there.

## GitHub Pages

Host this from the `main` branch, root folder, in a public repository.

1. On GitHub, signed in as `ramjet216`, create a public repository named `creditdation-classes`. Do not add a README, license, or `.gitignore` in the GitHub form if you will push this project as the first commit.
2. From this project, on the branch that contains `index.html`:

```bash
git remote add github git@github.com:ramjet216/creditdation-classes.git
git push github cursor/creditdation-classes-4ca4:main
```

If GitHub asks you to sign in, use the `ramjet216` account.

3. In that repository, open Settings, then Pages. Under Build and deployment, choose Deploy from a branch. Set the branch to `main` and the folder to `/ (root)`. Save.
4. After the Pages build finishes, the site is at https://ramjet216.github.io/creditdation-classes/

## Custom domain later

`classes.creditdation.com` had no DNS record on December 15, 2026. This project does not include a `CNAME` file.

GitHub Pages redirects the `github.io` address to the name in a `CNAME` file. If that name does not resolve yet, both addresses fail. Add the file only after the DNS record exists.

When you are ready to point the name at this site:

1. At the DNS host for `creditdation.com`, add a CNAME record. Host: `classes`. Target: `ramjet216.github.io`.
2. Wait until `classes.creditdation.com` resolves to `ramjet216.github.io`.
3. Add a file named `CNAME` in the repository root. The file should contain only this line:

```
classes.creditdation.com
```

4. In GitHub Pages settings, set the custom domain to `classes.creditdation.com`. Turn on Enforce HTTPS after GitHub finishes the certificate.

Do not change DNS until you have decided to take that step.
