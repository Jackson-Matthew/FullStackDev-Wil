# Deploying the BlastPro API to MonsterASP.NET (free plan)

The free plan allows **one website and one database**, so it hosts `BlastPro.Api` and its SQL Server
database. The MVC site (`BlastPro.Mvc`) is a front end with no database of its own: every page calls the
API through `ApiBaseUrl`, so it has to be hosted somewhere else (or run locally) and pointed at this API.

## 1. Create the site and database (Monster control panel)
1. Sign up at monsterasp.net and create a **website**. It gets a free `*.runasp.net` address.
2. Create a **database** and pick **SQL Server**. Copy the connection details from the panel.
3. **Open a support ticket asking for HTTPS on the site.** The free plan doesn't turn it on
   automatically, and the API redirects to HTTPS outside Development. The Android release build also
   refuses non-HTTPS URLs. Do this first, because it waits on support.

## 2. Production settings (never committed)
```powershell
Copy-Item BlastPro.Api\appsettings.Production.example.json BlastPro.Api\appsettings.Production.json
```
Fill in:
- `ConnectionStrings:DefaultConnection`: the connection string from the Monster panel.
- `Jwt:Key`: a new random secret of at least 32 characters. Generate one with:
  ```powershell
  [Convert]::ToBase64String((1..48 | ForEach-Object { Get-Random -Maximum 256 }) -as [byte[]])
  ```

`appsettings.Production.json` is in `.gitignore`. It is published with the app, but it never goes to Git.
The app runs as `Production` on Monster by default, so no environment variable is needed.

## 3. Publish from Visual Studio (Web Deploy)
1. In the Monster panel, open the website, find **Deploy → WebDeploy**, and download the publish profile.
2. In Visual Studio, right-click **BlastPro.Api** → **Publish** → **Import Profile** and choose the file.
   The profile holds your deploy password; `Properties/PublishProfiles/` is git-ignored.
3. Settings: Configuration `Release`, Target framework `net10.0`, Deployment mode
   **Framework-dependent**. Then click **Publish**.

On first start the API runs its EF migrations against the Monster database and creates the roles.
Production does not seed demo data. Create the demo company through the site's registration page.

## 4. Check it
- Opening `https://<your-site>.runasp.net/api/projects` should return `401`
  (that means the API is running). Swagger is only on in Development, so the root URL shows a 404,
  which is expected.
- If the site shows a 500.30 error, the settings file is usually missing or wrong (connection string or
  `Jwt:Key`). Turn on stdout logging in the panel, or check the logs folder there.

## 5. Point the clients at it
- **Android:** build with
  `.\gradlew assembleRelease -PblastProApiUrl=https://<your-site>.runasp.net/`
  or change the default URL in `BlastPro.Android/app/build.gradle.kts` (it still points at the old Azure
  API).
- **MVC site:** see section 6 (Render). To run it locally against the hosted API instead, set the
  `ApiBaseUrl` environment variable to `https://<your-site>.runasp.net` before `dotnet run`.

## 6. MVC site on Render (free plan)
The repo already has `BlastPro/BlastPro/Dockerfile` and a `render.yaml` Blueprint at the repo root.
1. Push the repo to GitHub (Render deploys from GitHub).
2. Go to render.com → **New → Blueprint**, pick the repo, and Render reads `render.yaml`.
   - Or do it by hand: **New → Web Service**, runtime **Docker**, Dockerfile path
     `BlastPro/BlastPro/Dockerfile`, Docker context `BlastPro/BlastPro`, instance type **Free**.
3. When Render asks for `ApiBaseUrl`, enter `https://<your-site>.runasp.net` with no trailing path.
   For a manual service, add it under **Environment**, plus `PORT` = `8080`.
4. Deploy. The site gets a free `https://blastpro-web.onrender.com` style address with HTTPS.
   Free Render services also support a custom domain under **Settings → Custom Domains** if you own one.

What the image already handles:
- Installs Liberation fonts, so PDF reports work on Linux.
- Trusts Render's forwarded HTTPS headers, so login redirects and secure cookies behave.

Render free-plan limits:
- **Sleeps after 15 minutes without traffic.** The first request takes up to about a minute to wake it.
  **Open the site a few minutes before presenting.** The Monster API can also be slow on its first hit.
- Restarting or waking the site creates new login-cookie keys, so anyone signed in has to log in again.
  That's harmless for a demo.

## Free-plan limits to keep in mind
- 256 MB RAM, shared server, Germany datacenter, no automatic backups, no guarantees.
- Free `*.runasp.net` / `*.tryasp.net` subdomains only. Custom domains need a Premium plan.
- No outgoing email. This doesn't affect BlastPro: password reset email delivery is development-only.
- Free plan GitHub deploys are a manual "Pull and Publish". Publishing from Visual Studio is simpler.
