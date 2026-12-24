# Company Landing Page

A clean, modern, responsive company landing page built using only **HTML5** and **CSS3**, containerized with **Docker (Nginx)**, and deployed automatically via a **Jenkins Declarative Pipeline** across separate build and deployment agents.

## Project File Structure

```text
company-website/
│
├── index.html      # Complete semantic HTML5 landing page
├── style.css       # Complete CSS3 styling and responsive media queries
├── Dockerfile      # Builds the static site into an official Nginx image
├── Jenkinsfile     # Multi-agent Jenkins Declarative Pipeline (no SSH)
└── README.md       # Project documentation
