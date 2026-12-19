# Najaf Ali - Portfolio Website

Personal portfolio of Najaf Ali, Junior Data Analyst and BI Analyst.
Built with plain HTML and CSS, served locally with Docker (nginx) and published with GitHub Pages.

## Run locally with Docker
```bash
docker build -t portfolio .
docker run -d --name my-portfolio -p 8080:80 portfolio
```
Open http://localhost:8080

## Live site
https://najafali06.github.io/My-Portfolio/

## Files
- `index.html` - page content
- `style.css` - styling
- `Dockerfile` - nginx image that serves the site

Built for the Operating Systems Lab open-ended project.
