# ThoughtFeed — A Full-Stack CRUD App

A full-stack social-feed application inspired by Quora, built with Express, EJS, and vanilla CSS. Users can create, view, edit, and delete posts in a simple, styled feed interface.

## Features

- **Create** — Add a new post with a username and content
- **Read** — View all posts in a feed, or click into a single post's detail page
- **Update** — Edit an existing post's content
- **Delete** — Remove a post from the feed
- Clean, responsive UI styled with custom CSS
- RESTful routing using `method-override` for PATCH/DELETE support in HTML forms

## Tech Stack

- **Backend:** Node.js, Express
- **Templating:** EJS
- **Styling:** Custom CSS (no framework)
- **Utilities:** `uuid` (unique post IDs), `method-override` (PATCH/DELETE via HTML forms)
- **Data storage:** In-memory array (no database — see note below)

## Project Structure

```
.
├── index.js          # Express server and all routes
├── views/
│   ├── index.ejs      # Main feed — lists all posts
│   ├── new.ejs         # Form to create a new post
│   ├── show.ejs        # Single post detail view
│   └── edit.ejs         # Form to edit an existing post
├── public/
│   └── style.css        # All styling
└── package.json
```

## Routes

| Method | Route             | Description                       |
|--------|--------------------|------------------------------------|
| GET    | `/posts`            | View all posts                     |
| GET    | `/posts/new`         | Show form to create a new post     |
| POST   | `/posts`             | Create a new post                  |
| GET    | `/posts/:id`         | View a single post                 |
| GET    | `/posts/:id/edit`    | Show form to edit a post           |
| PATCH  | `/posts/:id`         | Update a post                      |
| DELETE | `/posts/:id`         | Delete a post                      |

## Getting Started

1. Clone the repo:
   ```bash
   git clone <your-repo-url>
   cd <repo-folder>
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   node index.js
   ```

4. Open your browser to:
   ```
   http://localhost:8080/posts
   ```

## Known Limitations

- **Data is not persisted.** Posts are stored in a plain in-memory JavaScript array, so all data resets every time the server restarts. This was a deliberate scope choice for learning core CRUD and REST concepts before adding a database layer.
- **No authentication.** Anyone can create, edit, or delete any post — there's no concept of post ownership.



## Author

Built by Shrasthi Singh as a hands-on project to practice full-stack CRUD development with Express and EJS.
