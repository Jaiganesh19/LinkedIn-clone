# LinkedIn Clone (HTML & CSS)

A multi-page, front-end only clone of the LinkedIn application, built with plain **HTML** and **CSS**. The pages follow a hand-drawn workflow: **Launch Application → Home Page → Profile / Home / Jobs / Networks / Notifications**.

No JavaScript, frameworks or build tools are used.

## Pages

| File | Description |
|------|-------------|
| `home.html` | Home feed: profile card, start a post, posts with Connect, Like, Comment, Share, Save and Message, LinkedIn News |
| `networks.html` | My Network: Invitations (New Requests), Connected, Suggestions |
| `jobs.html` | Jobs: Role, Location, Experience, Filters, Customize, Upload Resume, job listings |
| `notifications.html` | Notifications: New Posts, Messages, Requests, Responses |
| `profile.html` | Profile: Name, Email, Educational Details, Projects, Experience, Posts, Edit |
| `style.css` | Shared stylesheet used by all pages |

## Features

- LinkedIn-style top navigation bar with an active tab indicator
- App-style bottom tab bar on mobile screens
- Responsive card layouts (3-column, 2-column and single-column)
- CSS-only Like and Save toggles
- Consistent colour theme and typography across all pages

## Project Structure

```
linkedin/
├── home.html
├── networks.html
├── jobs.html
├── notifications.html
├── profile.html
├── style.css
└── README.md
```

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open the project folder.
3. Open `home.html` in any web browser.

Keep all files in the same folder so the pages and `style.css` stay linked.

## Tech Stack

- HTML5
- CSS3 (Flexbox, Grid, media queries)

## Note

All names, companies and job listings are placeholder data used for demonstration only. This project is for learning purposes and is not affiliated with LinkedIn.

## Author

Jai Ganesh J
