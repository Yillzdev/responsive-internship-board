# Responsive Internship Board

An accessible internship listing page built with plain HTML, CSS, and JavaScript, with an Express REST API backed by SQLite.

**Live preview:** https://yillzdev.github.io/responsive-internship-board/

## Features

- Internship cards rendered from `internships.json`
- Search by title, skill, location, or mode
- Domain filter, empty state, and error state
- Responsive layout: 1 column on mobile, 2 on tablet, 3 on desktop
- Accessible labels, skip link, visible focus styles, and live result count
- REST API with validation, pagination, and persistent SQLite storage

## Screenshots

### Desktop
![Desktop view](screenshots/desktop.png)

### Mobile
![Mobile view](screenshots/mobile.png)

## Run locally

Requires Node.js 22.13 or newer.

```powershell
npm install
npm start
```

Open <http://localhost:3000> for the board. The API is at <http://localhost:3000/api/internships>.

## API model

```json
{
  "id": "INT-106",
  "title": "Backend Intern",
  "domain": "Full Stack Development",
  "mode": "Remote",
  "location": "India",
  "skills": ["Node.js", "SQL"],
  "openings": 2
}
```

SQLite stores records in `internships.db`, which is created and seeded when the server starts.

## Endpoints

- `GET /api/internships?page=1&limit=10` — paginated list
- `GET /api/internships/:id` — internship detail
- `POST /api/internships` — create
- `PUT /api/internships/:id` — replace
- `PATCH /api/internships/:id` — partially update
- `DELETE /api/internships/:id` — delete

Example:

```powershell
curl http://localhost:3000/api/internships
curl -Method Post http://localhost:3000/api/internships `
  -ContentType "application/json" `
  -Body '{"title":"Backend Intern","domain":"Full Stack Development","mode":"Remote","location":"India","skills":["Node.js","SQL"],"openings":2}'
```

Errors use a consistent JSON shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid internship data",
    "details": {
      "title": "Must be a non-empty string"
    }
  }
}
```

## Tech

HTML5, CSS3, vanilla JavaScript, Node.js, Express, and SQLite.
