<img src=".github/readme-banner.svg" width="100%" alt="Personal Portfolio · HTML, CSS, JavaScript">

# Mujeeb Ur Rehman · Personal portfolio

This is the static HTML and CSS edition of my portfolio. The page introduces my computer science background, education, skills and projects, with a contact section at the end.

[View the page source](index.html) · [Explore the Next.js edition](https://github.com/mujeeb-ali/mujeeb_ur_rehman_portfolio)

[![Portfolio project gallery](.github/preview.svg)](https://mujeeb-ali.github.io/#projects)

[Explore the project gallery](https://mujeeb-ali.github.io/#projects)

## How the page loads

Open the Projects link and watch the URL change to `#projects`. The browser moves to a section of the same document.

```mermaid
flowchart LR
A[index.html] --> B[Browser]
C[Profile image] --> B
D[Tailwind and icons] --> B
B --> E[Page sections]
```

## Preview locally


```sh
git clone https://github.com/mujeeb-ali/mujeeb-ali.github.io.git
cd mujeeb-ali.github.io
```

Open `index.html` in a browser, or serve the project with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost:8000](http://127.0.0.1:8000). No package installation or build step is required.

## Update the page

Edit the sections in [index.html](index.html), check the styling in [style.css](style.css) and keep [me1.jpg](me1.jpg) beside the page. After editing, check the navigation links to Home, About, Skills, Education, Projects and Contact at desktop and mobile widths.
