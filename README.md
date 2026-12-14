# ISIT 2027 workshop website

A responsive, four-page workshop website with Home, Call for Papers, Schedule, and Accepted Papers. All unconfirmed content is explicitly marked as forthcoming. No build tools or dependencies are required.

## Edit content

Edit `index.html` for the workshop title and overview, `call-for-papers.html` for topics, deadlines, and submission instructions, `schedule.html` for the program, and `accepted-papers.html` for accepted paper titles and authors. Edit `assets/style.css` for colors and layout. Update the page title and description in the HTML head when the workshop name is confirmed.

## Preview

Run preview commands from inside `Web/`.

Open `index.html` in a browser, or run `python3 -m http.server 8000` in this directory and visit http://localhost:8000.

## Publish at https://taiit-p3.github.io/

1. Create or use the GitHub user or organization **taiit-p3**. This account name is required for that exact URL.
2. Under that account, create a public repository named **taiit-p3.github.io**.
3. Upload the **contents of `Web/`** to the repository root on its `main` branch, including the hidden `.github/workflows/pages.yml` and `.gitignore` files. Do not upload `Web` as an enclosing folder. If using Git, use `Web/` as the website repository root and set the remote to `https://github.com/taiit-p3/taiit-p3.github.io.git`.
4. In the repository, open **Settings → Pages → Build and deployment → Source**, and choose **GitHub Actions**.
5. Push a change to `main` or run the deployment workflow from the Actions tab. After it succeeds, visit https://taiit-p3.github.io/.

The deployment workflow publishes only the four HTML pages and `assets/`; local documents and this README are excluded from the website artifact. No custom-domain CNAME is needed for a github.io address.

If the account has a different name, its root Pages address will be `https://ACCOUNT.github.io/`. A normal project repository instead publishes under `https://ACCOUNT.github.io/REPOSITORY/`.

## Structure

- `index.html`: Home
- `call-for-papers.html`: Call for Papers
- `schedule.html`: Schedule
- `accepted-papers.html`: Accepted Papers
- `assets/style.css`: responsive styling
- `.github/workflows/pages.yml`: automatic GitHub Pages deployment

The layout is inspired by the academic workshop format at https://niuxueyan.github.io/it4llm/; its workshop text and people have not been copied.
