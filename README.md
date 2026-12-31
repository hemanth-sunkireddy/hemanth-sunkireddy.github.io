# hemanth-sunkireddy.github.io

Personal portfolio of Hemanth Kumar Reddy Sunkireddy, backend engineer.

Live site: https://hemanth-sunkireddy.github.io

## Pages

| File | Content |
|---|---|
| `index.html` | Introduction and links to the other pages |
| `experience.html` | Work experience, most recent first |
| `projects.html` | RookDB, Network File System, Multimodal Video QA |
| `skills.html` | Languages, tools and databases |
| `education.html` | Education |
| `community.html` | Teaching, ACM SIGMOD, E-Cell and hackathons |

All pages share `style.css`. The site is plain HTML and CSS, with no build step or dependencies.

## Run locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Editing

The navigation bar and footer are repeated in every page, so a change to either must be made in all six HTML files.

## Deployment

GitHub Pages serves the site from the `main` branch. Pushing to `main` publishes the changes.
