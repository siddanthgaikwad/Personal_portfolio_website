# Siddanth Gaikwad — Portfolio

**DevOps | Machine Learning | Full Stack Developer** — Docker • Kubernetes •
CI/CD • Python • MERN • Spring Boot. 2026 B.Tech CSE (Lovely Professional
University), Hyderabad, available to join immediately.

🔗 **Live:** https://siddanthgaikwad.github.io/Personal_portfolio_website/
· GitHub: https://github.com/siddanthgaikwad
· LinkedIn: https://www.linkedin.com/in/siddanthgaikwad/

## About

Static single-page portfolio (HTML/CSS/JavaScript, no build step) presenting
9 projects with dates, skills and links, important certifications with
credential IDs, education, and contact details — balanced equally across
DevOps, Machine Learning/AI, and Full Stack. The hero keeps the suit photo
already in `images/`; project thumbnails and fonts are vendored static
assets already in the repository.

## Featured live projects

| Project | Live demo |
|---|---|
| InstaStay — hotel booking (MERN) | https://stayinsta.vercel.app |
| Jharkhand Tourism Platform (MERN) | https://jharkhandgo.vercel.app |
| SnipRoute — URL shortener | https://sniproute.vercel.app |
| RealEstiMate — house-price estimator | https://realestimate.vercel.app |
| WordFlow — next-word prediction (LSTM) | https://wordflow-lstm.vercel.app |
| This portfolio (GitHub Pages) | https://siddanthgaikwad.github.io/Personal_portfolio_website/ |

Honest notes: InstaStay checkout is a labelled demo booking (Stripe not
configured, no card charged); Jharkhand AI itinerary keys are not configured
in the live demo yet. Computer-vision projects (Vehicle, PPE, Hospital Bed)
run locally with Docker/Kubernetes or as a CLI and are not hosted live.

## Run locally

No dependencies, environment variables, or secrets. Serve the folder with
any static server:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Structure

```text
.
├── index.html        # single page: hero, about, skills, 9 projects,
│                     # certifications, education, contact
├── css/style.css     # custom styles (Bootstrap/vendor CSS alongside)
├── js/main.js        # custom interactions (vendor JS alongside)
├── scss/style.scss   # SCSS source for custom styles
├── images/           # suit hero photo + project/certificate images
├── fonts/, lib/      # vendored icon fonts and JS/CSS libraries
└── README.md
```

## Deployment

GitHub Pages from the `main` branch of this repository — pushing to `main`
publishes the site. There is no Docker/Kubernetes deployment for this
static site, and no backend or database.

## Author

**Gaikwad Siddanth** — GitHub: https://github.com/siddanthgaikwad
