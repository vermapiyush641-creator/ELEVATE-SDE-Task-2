# CredVault — Certificate Issuing & Verification Platform

A responsive frontend prototype built for **ELEVATE SDE Internship – Task 2**.

## Features
- Home page with navigation to all public services
- Certificate request form with required-field and 10-digit phone validation
- Application tracking by Application ID
- Public certificate verification by Certificate ID
- Admin login (`admin` / `admin`)
- Admin application management: Issue and Reject
- Admin certificate management: Revoke
- Dummy data persisted in browser `localStorage`
- Responsive layout for desktop and mobile

## Pages
| Route | Page |
|---|---|
| `/` | Home |
| `/request` | Request Certificate |
| `/track` | Track Application |
| `/verify` | Verify Certificate |
| `/admin/login` | Admin Login |
| `/admin/applications` | Applications |
| `/admin/certificates` | Certificates |

## Run locally
No build tools or dependencies are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Use the Admin Login link and enter `admin` as both username and password.

For best local routing behavior, you can also run a simple static server:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Demo data
- Application IDs: `APP-0001`, `APP-0002`, `APP-0003`
- Certificate ID: `CERT-1001`
- Admin username: `admin`
- Admin password: `admin`

New requests and admin actions are saved in the current browser's local storage. This is a frontend-only demonstration; data is not shared across browsers or devices.

## Screenshots
Add screenshots of all seven pages here before submission. Suggested filenames:
- `screenshots/01-home.png`
- `screenshots/02-request.png`
- `screenshots/03-track.png`
- `screenshots/04-verify.png`
- `screenshots/05-admin-login.png`
- `screenshots/06-admin-applications.png`
- `screenshots/07-admin-certificates.png`

You can capture screenshots using your browser or device and place them in the `screenshots/` folder.

## Tech stack
HTML5 · CSS3 · Vanilla JavaScript · Browser localStorage

## Note
This project follows the supplied Task 2 SRS. It is a frontend prototype and does not include a backend, database, real authentication, or real certificate issuance authority.
