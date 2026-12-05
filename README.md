# Rakibul Hasan · Portfolio

Personal portfolio: https://rakibulhasan777.github.io/

A light, hand-built static site (HTML, CSS, and a little JavaScript). No frameworks or build step.

## Structure
- `index.html`: the whole page
- `assets/css/style.css`: styles (colors are set at the top under `:root`)
- `assets/js/main.js`: WhatsApp link, menu, scroll animations, project filters
- `assets/img/`: photo, icons, social preview, and project illustrations
- `resume.pdf`: Data Science resume
- `cv-academic.pdf`: academic CV
- `blog/post-template.html`: copy this to write a new blog post

## Common edits
- **Update a resume:** replace `resume.pdf` or `cv-academic.pdf`, keeping the same file name.
- **Change the WhatsApp number or greeting:** edit `WA_NUMBER` and `WA_TEXT` at the top of `assets/js/main.js`.
- **Add a GitHub link to a project:** in that project's card in `index.html`, replace
  `<span class="soon">…Code coming soon</span>` with
  `<a href="https://github.com/Rakibulhasan777/REPO" target="_blank" rel="noopener">Code</a>`.
- **Publish a blog post:** see the comment above the Blog section in `index.html`.
