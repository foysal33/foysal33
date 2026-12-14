# Lutfor Rahaman Foysal — Personal Portfolio

A responsive personal portfolio website with a React frontend, Express API, MongoDB database, and a protected admin dashboard.

## Profile information used

- **Name:** Lutfor Rahaman Foysal
- **Role:** Computer Hardware and Network Engineer
- **Location:** Gazipur, Bangladesh
- **Email:** lutforrahmanfoysal@gmail.com
- **GitHub:** https://github.com/foysal33
- **Education:** Impu Angel School (SSC, 2018–2020); Bgift Technology Science and Engineering College (Diploma, 2021–2025); Uttara University (BSc, from 2025)
- **Skills:** Computer Building, Computer Troubleshooting, Computer Accessories, Network Setup, Network Equipment Handling, Network Monitoring

Some fields in the supplied information form were blank. The website therefore does not invent work experience, projects, blog posts, phone numbers, or social links. Add these later in the Admin Dashboard.

## Features

- Responsive portfolio pages and mobile navigation
- Dark/light theme (remembers the visitor's choice and respects OS preference initially)
- Profile, education timeline, skills, project showcase, blog and contact form
- Live public GitHub repository list from the GitHub API
- Admin login using a bcrypt password hash and JWT
- Admin CRUD for projects, skills and blog posts
- Contact message inbox with read/unread state
- Basic page-view and content analytics
- MongoDB-backed content and messages
- Rate limits on login and contact form endpoints

## Requirements

- Windows 10/11, macOS, or Linux
- Node.js 20 or newer (LTS recommended)
- npm
- MongoDB local installation **or** a MongoDB Atlas database
- VS Code recommended

## 1. Install dependencies

Open this folder in VS Code. Open Terminal → New Terminal and run:

```bash
npm install
```

## 2. Configure the backend

1. Open the `server` folder.
2. Copy `.env.example` to a new file named `.env`.
3. Set `MONGODB_URI`, `JWT_SECRET`, `ADMIN_EMAIL`, `CLIENT_ORIGIN`.
4. Create a password hash.

From a terminal in the `server` folder:

```bash
node create-admin-hash.js "Use-A-Strong-Password-At-Least-12"
```

Copy the printed hash into `ADMIN_PASSWORD_HASH` in `server/.env`, and set `ADMIN_EMAIL` to the admin email you want to use. **Do not put the plain password in the environment file.**

Example `server/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/foysal_portfolio
JWT_SECRET=replace-with-a-long-random-secret
ADMIN_EMAIL=you@example.com
ADMIN_PASSWORD_HASH=paste-the-generated-bcrypt-hash-here
CLIENT_ORIGIN=http://localhost:5173
```

For MongoDB Atlas, use the connection string provided by your own Atlas cluster instead of the local URI. Never share your database password or `.env` file.

## 3. Start the website locally

Make sure MongoDB is running. From the project root:

```bash
npm run dev
```

Open:

- Portfolio: http://localhost:5173
- Admin Dashboard: http://localhost:5173/admin
- API health check: http://localhost:5000/api/health

Sign in with the admin email and the original password used to generate the hash.

## 4. Add your projects and articles

After signing in at `/admin`:

- Projects: create a title, description, comma-separated tags, demo URL and GitHub URL.
- Skills: add or remove skill names.
- Blog Posts: publish Markdown articles.
- Messages: read, mark as read, reply by email, or delete.

The public website reads its projects, skills, and blog posts from MongoDB.

## 5. GitHub profile / repository setup

This ZIP includes `GITHUB_PROFILE_README.md`. To show a README directly on your GitHub profile, create a **public repository named exactly `foysal33`** (same as your GitHub username), then copy the contents of `GITHUB_PROFILE_README.md` into that repository's `README.md`.

For the portfolio website source code, create a separate **public** repository, for example `foysal-portfolio`.
2. Upload this project folder (do not upload `.env` or `node_modules`).
3. Keep this README in the repository.
4. The portfolio's GitHub section reads public repositories for the account `foysal33`.

Commands:

```bash
git init
git add .
git commit -m "Create personal portfolio website"
git branch -M main
git remote add origin https://github.com/foysal33/foysal-portfolio.git
git push -u origin main
```

If you already created a repository with a different name, use its exact URL in the `git remote add origin` command.

## 6. Deployment notes

The frontend can be deployed to Vercel. The Express API and MongoDB need a reachable backend host and database.

For a production deployment:
- Deploy the `server` folder to a Node.js host (for example Render, Railway, or another Node host).
- Create a MongoDB Atlas database.
- Set the backend environment variables on the hosting provider.
- Deploy the `client` folder to Vercel.
- Set `VITE_API_URL` in Vercel to your deployed API base URL, ending in `/api`.
- Set `CLIENT_ORIGIN` on the backend to your deployed Vercel website URL.
- Configure the Vercel SPA rewrite so `/admin` serves `index.html` (see `client/vercel.json`).

Do not deploy with the example credentials. Use unique strong credentials and keep secrets out of GitHub.

## Important limitations / next steps

- The supplied form did not include actual project descriptions, work experience, CV, LinkedIn, or extra social URLs. Add real information when available.
- A CV download button is not shown until a CV file is provided.
- Project image uploads are not included in this first version; add image hosting/storage before enabling uploads.
- The GitHub section displays public repositories. A contribution calendar requires a separate GitHub contribution-data integration and is not represented as live contribution statistics here.
- Contact form messages are stored in MongoDB. Set up an email notification provider separately if you want email alerts.
- Before public launch, test login, contact submission, database backups, and production environment variables.

## Folder structure

```text
foysal-portfolio/
├── client/
│   ├── public/images/profile.jpg
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       └── styles.css
├── server/
│   ├── src/
│   │   ├── middleware/auth.js
│   │   ├── models/index.js
│   │   ├── routes/admin.js
│   │   ├── routes/public.js
│   │   └── index.js
│   ├── .env.example
│   └── create-admin-hash.js
├── .gitignore
└── package.json
```
