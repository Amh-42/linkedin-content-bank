<div align="center">

<img src=".github/banner.svg" alt="LinkedIn Content Bank: A mobile first bank for LinkedIn post ideas and scheduling" width="100%">

<h3>A small Flask CMS for collecting, scheduling and marking off LinkedIn post ideas.</h3>

<p>
<a href="#features">Features</a> ·
<a href="#getting-started">Getting started</a> ·
<a href="#deployment">Deployment</a>
</p>

<p>
<img src="https://img.shields.io/badge/Licence-MIT-16a34a?style=flat-square" alt="Licence: MIT">
<img src="https://img.shields.io/badge/Flask-2.3-000000?style=flat-square" alt="Flask: 2.3">
<img src="https://img.shields.io/badge/Database-SQLite-003b57?style=flat-square" alt="Database: SQLite">
<img src="https://img.shields.io/badge/UI-Bootstrap%205-7952b3?style=flat-square" alt="UI: Bootstrap 5">
</p>

</div>

---

Post ideas get lost in notes and chats. This keeps them **in one list with a status**, from draft to scheduled to posted.

## Features

- Capture ideas with title, type, description and resources
- Cover image upload, up to 16 MB
- Scheduling and a mark as posted action
- A simple CMS view, designed for phones

## Getting started

```bash
pip install -r requirements.txt
python app.py
```

Then open `http://localhost:9000`. The SQLite database `content_bank.db` is created for you.

> [!WARNING]
> There is no login, the secret key is fixed in the source and debug mode is on when run directly. Keep it on your own machine unless you change that.

## Deployment

cPanel steps and troubleshooting are in [DEPLOYMENT.md](DEPLOYMENT.md). `check_environment.py` prints a diagnostic report on the server.

## Repository

```text
app.py               routes and database
templates/           pages
static/              styles, scripts and uploads
passenger_wsgi.py    cPanel entry point
```

Files under `static/uploads/` are sample uploads and are not covered by the licence below.

## License

[MIT](LICENSE.md) © Anwar Misbah

<div align="center"><br><sub>Collect · Schedule · Post</sub></div>
