# Aashi Kumari | Developer portfolio

[**View the live portfolio**](https://aashikumari-portfolio.netlify.app) · [GitHub](https://github.com/AashiKumari15) · [Email me](mailto:aashikri16@gmail.com)

I’m a Computer Science and Engineering student at Darbhanga College of Engineering, graduating in 2027. I’m interested in Java backend development, particularly how applications validate input, handle database failures and protect records when multiple users make changes.

I built this responsive portfolio with **HTML, CSS and JavaScript**. It brings together my projects, technical skills, education and contact information on one page, with a repository section that updates from GitHub.

## Explore my Java projects

| Project | Engineering decision | Code to review |
| --- | --- | --- |
| [MyEcommerce](https://github.com/AashiKumari15/MyEcommerce) | A Spring MVC application for managing customers and products. Integration tests check what users see when validation or database writes fail. | [MockMvc and H2 tests](https://github.com/AashiKumari15/MyEcommerce/blob/main/src/test/java/com/ecommerce/ShopTest.java) |
| [Library Management System](https://github.com/AashiKumari15/Library-Management-System) | A Java console application that uses a conditional MySQL update to prevent two borrowers from checking out the same copy. | [JDBC lending logic](https://github.com/AashiKumari15/Library-Management-System/blob/main/src/main/java/library/JdbcBookDao.java) |

## How the portfolio stays current

I wanted new work to appear on the site without manually rewriting project cards. [The JavaScript](script.js) requests the six most recently updated public repositories through the GitHub REST API. It prefers original work and displays up to four cards. If the response contains only forks, it uses the first four results.

If the request fails, visitors still get a direct link to my GitHub repositories. The two project links above also provide a stable route to the Java code, regardless of which repositories I updated most recently.

## Source guide

| File | What to look for |
| --- | --- |
| [index.html](index.html) | Page sections, project content, education and contact links |
| [style.css](style.css) | Responsive layouts, typography and project cards |
| [script.js](script.js) | GitHub API requests, fallback links and scroll reveals using IntersectionObserver |

## Run locally

```bash
git clone https://github.com/AashiKumari15/personal-portfolio.git
cd personal-portfolio
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000) in a browser. This example uses Python 3 to serve the static files. Any local static server works, and there is no build step.

**Try the fallback:** Block the request to `api.github.com` in your browser’s developer tools and reload the local page. The repository section should show a link to GitHub. Unblock the request and refresh to see the cards again.
