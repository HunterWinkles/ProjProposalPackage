# ProjProposalPackage
project-03-portfolio/      <- Root repository
│
├── index.html             <- Homepage (intro + portfolio highlights)
├── about.html             <- About page (bio + contact info)
├── style.css              <- External stylesheet for both pages
├── README.md              <- Describes the new portfolio website project
│
└── docs/
    ├── scope.md           <- Project Scope Statement
    ├── plan.md            <- Project Plan with WBS and Risk Analysis
    └── retrospective.md   <- Reflection on building this proposal
# Hunter Winkles Personal Portfolio

Welcome to my personal portfolio website project proposal! This website showcases my skills, projects, and experience in a clean and simple format.

## Website Prototype

The prototype consists of two pages:

1. **Homepage** - Highlights my projects and key skills.
2. **About Page** - Includes a brief bio, background, and contact information.

Check out the live website prototype here: [Portfolio Prototype](https://your-github-username.github.io/project-03-portfolio/)

This project demonstrates the planning, documentation, and basic web design skills I developed during CMPA 3301.
# Project Scope Statement - Personal Portfolio Website

## Project Purpose
The purpose of this project is to propose a personal portfolio website to showcase my skills, projects, and professional experience. This website will serve as an online professional presence for potential employers, collaborators, and clients.

## Objectives
- Create a simple, responsive, and professional two-page prototype.
- Highlight key projects and skills effectively.
- Provide an About page with a biography and contact information.
- Ensure ease of navigation and clear visual hierarchy.

## Deliverables
1. Two-page website prototype (HTML & CSS)
   - Homepage: Project highlights and skill overview
   - About Page: Biography and contact details
2. Documentation
   - Project Scope Statement (this document)
   - Project Plan with Risk Analysis and Work Breakdown Structure
   - Retrospective reflecting on project proposal creation

## Constraints
- Only two pages are required for the prototype.
- Limited to basic HTML and CSS (no frameworks or advanced JavaScript).
- The website must be hosted on GitHub Pages.

## Assumptions
- The website will not be fully implemented beyond the prototype.
- The content for projects and biography is accurate and up-to-date.
# Project Plan - Personal Portfolio Website

## Work Breakdown Structure (WBS)

1. **Planning**
   - Define project goals
   - Select portfolio content
2. **Design**
   - Sketch layout for homepage
   - Sketch layout for about page
3. **Development**
   - Create `index.html`
   - Create `about.html`
   - Apply CSS styling in `style.css`
4. **Documentation**
   - Write scope.md
   - Write plan.md
   - Write retrospective.md
5. **Testing & Review**
   - Test links and navigation
   - Review visual design
   - Prepare README.md
6. **Deployment**
   - Push to GitHub repository
   - Enable GitHub Pages

## Risk Analysis (TAME Framework)

| Risk | Threat Level | Avoidance/Mitigation |
|------|-------------|-------------------|
| Incorrect file linking | Medium | Test all links locally before pushing to GitHub |
| Styling issues | Low | Use consistent CSS classes and validate in browser |
| Repository setup errors | Low | Follow GitHub Pages setup checklist |
| Incomplete documentation | Medium | Review all docs before submission |
# Project Retrospective - Project 03: Final Project

## What Went Well
- Successfully planned and structured the project proposal package.
- Created a simple, clear, two-page prototype for the personal portfolio.
- All documentation and website files are organized in a professional GitHub repository.

## What Went Wrong
- Initial draft of the WBS required revision to clarify tasks.
- Some CSS styling adjustments took longer than expected.
- Needed multiple iterations to ensure proper GitHub Pages deployment.

## What I Would Do Differently
- Start with wireframes for the website layout to save time during development.
- Allocate more time for testing on multiple devices.
- Begin documentation earlier to reduce last-minute edits.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hunter Winkles Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Hunter Winkles</h1>
        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
        </nav>
    </header>
    <main>
        <section>
            <h2>Projects</h2>
            <ul>
                <li>Project 1: Example description</li>
                <li>Project 2: Example description</li>
                <li>Project 3: Example description</li>
            </ul>
        </section>
        <section>
            <h2>Skills</h2>
            <ul>
                <li>HTML & CSS</li>
                <li>Project Management</li>
                <li>Web Design Basics</li>
            </ul>
        </section>
    </main>
    <footer>
        <p>&copy; 2025 Hunter Winkles</p>
    </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Hunter Winkles</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>About Me</h1>
        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
        </nav>
    </header>
    <main>
        <section>
            <h2>Biography</h2>
            <p>Hello! I'm Hunter Winkles, a web development enthusiast and aspiring project manager. I enjoy creating small, functional web projects and managing projects from concept to completion.</p>
        </section>
        <section>
            <h2>Contact</h2>
            <p>Email: hunter@example.com</p>
        </section>
    </main>
    <footer>
        <p>&copy; 2025 Hunter Winkles</p>
    </footer>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    line-height: 1.6;
}

header {
    background-color: #333;
    color: #fff;
    padding: 1rem;
    text-align: center;
}

nav a {
    color: #fff;
    margin: 0 1rem;
    text-decoration: none;
}

main {
    padding: 2rem;
}

section {
    margin-bottom: 2rem;
}

footer {
    background-color: #333;
    color: #fff;
    text-align: center;
    padding: 1rem;
    position: relative;
    bottom: 0;
    width: 100%;
}
