# LibraM Knowledge Hub

LibraM is a PHP 8 + SQLite library automation suite that powers catalog management, role-based portals, and operational reporting. This home page links every deep-dive you need to demo, deploy, or extend the system.

## Start Here

1. **[Architecture](Architecture.md)** – Folder structure, technology stack, and deployment notes.
2. **[Admin Portal](Admin-Portal.md)** – End-to-end tour of every `/admin` module with screenshots.
3. **[Staff & Member Portals](Staff-and-Member-Portals.md)** – Experience maps for frontline staff and patrons.
4. **[Data Model](Data-Model.md)** – ER diagram highlights and schema references.

> Tip: Each page in this wiki mirrors the Markdown stored inside the main repo’s `wiki/` folder, so you can edit locally and push updates with git history.

## Visual Highlights

| Experience | Preview |
| ---------- | ------- |
| Public landing page | ![Landing page hero](images/landing-page.png) |
| Unified login portal | ![Unified login](images/login-admin.png) |
| Admin dashboard KPIs | ![Admin dashboard](images/admin-dashboard.png) |
| Staff workspace | ![Staff workspace cards](images/staff-dashboard.png) |
| Member portal | ![Member dashboard](images/member-dashboard.png) |

## How To Run LibraM Locally

```bash
cd src/backend
cp .env.example .env   # configure admin/staff/member defaults
composer install
php scripts/seed.php   # load demo data
php -S localhost:8081 -t public public/index.php
```

- Use `/login.php` to sign in as admin (`superadmin` / `superlibrary!23`), staff (`STF-1001` / `staff1001`), or member (`UGR/1234/13` / `Sara1234`).
- When capturing new UI tours, re-export the PNGs in `images/` so the Visual Highlights stay current.

## Need Help?

- Open a GitHub issue on the main `LibraM` repository.
- Ping the ICT/service-desk contacts listed inside the Staff portal’s support card for operational questions.
- For wiki edits, clone `https://github.com/addex12/LibraM.wiki.git`, modify the Markdown, and push to `master`.

Welcome aboard, and enjoy showcasing LibraM! :books:
