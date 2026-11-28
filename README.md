#  Create index.html
This is your README. READMEs are where you can communicate what your project is and how to use it.

Write your name on line 6, save it, and then head back to GitHub Desktop.
Web Development
PLP Web Development – Week 1 Assignment
My First Web Page
Revised assignment
Student: Mohamed Hassan Diriye
Program: Power Learn Project (PLP)
Module: Web Development
Week: 1
Repository: plp-webdev-week1
Technologies: HTML5, Git and GitHub
1. Create index.html
This is the main webpage. It includes semantic HTML5 elements, a profile image with descriptive alt text, internal navigation, a project section, and contact information.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal portfolio webpage created for the Power Learn Project Web Development Week 1 assignment.">
    <meta name="author" content="Abdirizak Hassan">
    <title>Abdirizak Hassan | Web Development Portfolio</title>
</head>

<body>

    <!-- Website Header -->
    <header>
        <h1>Abdirizak Hassan</h1>
        <p>Aspiring Web Developer | Power Learn Project Student</p>

        <!-- Main Navigation -->
        <nav aria-label="Main navigation">
            <ul>
                <li><a href="#about">About Me</a></li>
                <li><a href="#skills">My Skills</a></li>
                <li><a href="#projects">My Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Website Content -->
    <main>

        <!-- About Section -->
        <section id="about">
            <h2>About Me</h2>

            <figure>
                <img
                    src="images/profile.jpg"
                    alt="Profile photograph of Abdirizak Hassan"
                    width="200"
                >
                <figcaption>My Web Development Learning Journey</figcaption>
            </figure>

            <p>
                Welcome to my personal portfolio webpage.
                I am an aspiring web developer currently learning
                through the Power Learn Project (PLP).
            </p>

            <p>
                My goal is to develop practical technology skills,
                build professional websites, and use digital
                innovation to solve real-world problems.
            </p>
        </section>

        <!-- Skills Section -->
        <section id="skills">
            <h2>My Core Skills and Technologies</h2>

            <ul>
                <li>
                    <strong>HTML5:</strong>
                    Creating structured and semantic web pages.
                </li>
                <li>
                    <strong>Web Accessibility:</strong>
                    Developing inclusive websites using meaningful
                    headings, descriptive links, and alternative text.
                </li>
                <li>
                    <strong>Git and GitHub:</strong>
                    Managing project versions and maintaining
                    source code repositories.
                </li>
                <li>
                    <strong>Problem Solving:</strong>
                    Developing logical thinking and practical
                    technical solutions.
                </li>
            </ul>
        </section>

        <!-- Projects Section -->
        <section id="projects">
            <h2>My Learning Projects</h2>

            <article>
                <h3>Project 1: My First Web Page</h3>
                <p>
                    Developed a complete HTML5 webpage using
                    semantic elements, structured content,
                    and internal navigation.
                </p>
            </article>

            <article>
                <h3>Project 2: GitHub Repository</h3>
                <p>
                    Practiced creating a GitHub repository,
                    tracking project changes, writing documentation,
                    and publishing source code.
                </p>
            </article>

            <article>
                <h3>Project 3: Web Accessibility</h3>
                <p>
                    Applied accessibility principles through
                    descriptive image alternative text, meaningful
                    headings, and clear navigation links.
                </p>
            </article>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h2>Connect With Me</h2>

            <p>
                I welcome opportunities to learn, collaborate,
                and grow in the technology community.
            </p>

            <p>
                GitHub:
                <a
                    href="https://github.com/abdirizakhassan70-netizen"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    Visit My GitHub Profile
                </a>
            </p>
        </section>

    </main>

    <!-- Website Footer -->
    <footer>
        <p>
            &copy; 2026 Abdirizak Hassan.
            Created as part of the Power Learn Project
            Web Development Week 1 assignment.
        </p>
    </footer>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal portfolio webpage created for the Power Learn Project Web Development Week 1 assignment.">
    <meta name="author" content="Abdirizak Hassan">
    <title>Abdirizak Hassan | Web Development Portfolio</title>
</head>

<body>

    <!-- Website Header -->
    <header>
        <h1>Abdirizak Hassan</h1>
        <p>Aspiring Web Developer | Power Learn Project Student</p>

        <!-- Main Navigation -->
        <nav aria-label="Main navigation">
            <ul>
                <li><a href="#about">About Me</a></li>
                <li><a href="#skills">My Skills</a></li>
                <li><a href="#projects">My Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Website Content -->
    <main>

        <!-- About Section -->
        <section id="about">
            <h2>About Me</h2>

            <figure>
                <img
                    src="images/profile.jpg"
                    alt="Profile photograph of Abdirizak Hassan"
                    width="200"
                >
                <figcaption>My Web Development Learning Journey</figcaption>
            </figure>

            <p>
                Welcome to my personal portfolio webpage.
                I am an aspiring web developer currently learning
                through the Power Learn Project (PLP).
            </p>

            <p>
                My goal is to develop practical technology skills,
                build professional websites, and use digital
                innovation to solve real-world problems.
            </p>
        </section>

        <!-- Skills Section -->
        <section id="skills">
            <h2>My Core Skills and Technologies</h2>

            <ul>
                <li>
                    <strong>HTML5:</strong>
                    Creating structured and semantic web pages.
                </li>
                <li>
                    <strong>Web Accessibility:</strong>
                    Developing inclusive websites using meaningful
                    headings, descriptive links, and alternative text.
                </li>
                <li>
                    <strong>Git and GitHub:</strong>
                    Managing project versions and maintaining
                    source code repositories.
                </li>
                <li>
                    <strong>Problem Solving:</strong>
                    Developing logical thinking and practical
                    technical solutions.
                </li>
            </ul>
        </section>

        <!-- Projects Section -->
        <section id="projects">
            <h2>My Learning Projects</h2>

            <article>
                <h3>Project 1: My First Web Page</h3>
                <p>
                    Developed a complete HTML5 webpage using
                    semantic elements, structured content,
                    and internal navigation.
                </p>
            </article>

            <article>
                <h3>Project 2: GitHub Repository</h3>
                <p>
                    Practiced creating a GitHub repository,
                    tracking project changes, writing documentation,
                    and publishing source code.
                </p>
            </article>

            <article>
                <h3>Project 3: Web Accessibility</h3>
                <p>
                    Applied accessibility principles through
                    descriptive image alternative text, meaningful
                    headings, and clear navigation links.
                </p>
            </article>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h2>Connect With Me</h2>

            <p>
                I welcome opportunities to learn, collaborate,
                and grow in the technology community.
            </p>

            <p>
                GitHub:
                <a
                    href="https://github.com/abdirizakhassan70-netizen"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    Visit My GitHub Profile
                </a>
            </p>
        </section>

    </main>

    <!-- Website Footer -->
    <footer>
        <p>
            &copy; 2026 Abdirizak Hassan.
            Created as part of the Power Learn Project
            Web Development Week 1 assignment.
        </p>
    </footer>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal portfolio webpage created for the Power Learn Project Web Development Week 1 assignment.">
    <meta name="author" content="Abdirizak Hassan">
    <title>Abdirizak Hassan | Web Development Portfolio</title>
</head>

<body>

    <!-- Website Header -->
    <header>
        <h1>Abdirizak Hassan</h1>
        <p>Aspiring Web Developer | Power Learn Project Student</p>

        <!-- Main Navigation -->
        <nav aria-label="Main navigation">
            <ul>
                <li><a href="#about">About Me</a></li>
                <li><a href="#skills">My Skills</a></li>
                <li><a href="#projects">My Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Website Content -->
    <main>

        <!-- About Section -->
        <section id="about">
            <h2>About Me</h2>

            <figure>
                <img
                    src="images/profile.jpg"
                    alt="Profile photograph of Abdirizak Hassan"
                    width="200"
                >
                <figcaption>My Web Development Learning Journey</figcaption>
            </figure>

            <p>
                Welcome to my personal portfolio webpage.
                I am an aspiring web developer currently learning
                through the Power Learn Project (PLP).
            </p>

            <p>
                My goal is to develop practical technology skills,
                build professional websites, and use digital
                innovation to solve real-world problems.
            </p>
        </section>

        <!-- Skills Section -->
        <section id="skills">
            <h2>My Core Skills and Technologies</h2>

            <ul>
                <li>
                    <strong>HTML5:</strong>
                    Creating structured and semantic web pages.
                </li>
                <li>
                    <strong>Web Accessibility:</strong>
                    Developing inclusive websites using meaningful
                    headings, descriptive links, and alternative text.
                </li>
                <li>
                    <strong>Git and GitHub:</strong>
                    Managing project versions and maintaining
                    source code repositories.
                </li>
                <li>
                    <strong>Problem Solving:</strong>
                    Developing logical thinking and practical
                    technical solutions.
                </li>
            </ul>
        </section>

        <!-- Projects Section -->
        <section id="projects">
            <h2>My Learning Projects</h2>

            <article>
                <h3>Project 1: My First Web Page</h3>
                <p>
                    Developed a complete HTML5 webpage using
                    semantic elements, structured content,
                    and internal navigation.
                </p>
            </article>

            <article>
                <h3>Project 2: GitHub Repository</h3>
                <p>
                    Practiced creating a GitHub repository,
                    tracking project changes, writing documentation,
                    and publishing source code.
                </p>
            </article>

            <article>
                <h3>Project 3: Web Accessibility</h3>
                <p>
                    Applied accessibility principles through
                    descriptive image alternative text, meaningful
                    headings, and clear navigation links.
                </p>
            </article>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h2>Connect With Me</h2>

            <p>
                I welcome opportunities to learn, collaborate,
                and grow in the technology community.
            </p>

            <p>
                GitHub:
                <a
                    href="https://github.com/abdirizakhassan70-netizen"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    Visit My GitHub Profile
                </a>
            </p>
        </section>

    </main>

    <!-- Website Footer -->
    <footer>
        <p>
            &copy; 2026 Abdirizak Hassan.
            Created as part of the Power Learn Project
            Web Development Week 1 assignment.
        </p>
    </footer>

</body>
</html>
2. Create README.md
This is the professional documentation displayed when someone opens your GitHub repository.

# PLP Web Development – Week 1 Assignment

## My First Web Page

### Student Information
- **Name:** Mohamed Hassan Diriye
- **Program:** Power Learn Project (PLP)
- **Module:** Web Development
- **Week:** 1
- **Repository:** plp-webdev-week1
- **Technologies:** HTML5, Git and GitHub

---

## 1. Project Overview

This repository contains my Week 1 Web Development
assignment for the Power Learn Project (PLP).

The project demonstrates my understanding of
HTML fundamentals, semantic webpage development,
accessibility principles, and version control
using Git and GitHub.

The objective is to create a structured,
accessible, and meaningful personal webpage
using HTML5.

## 2. Project Objectives

The main objectives of this assignment are to:

1. Create a complete HTML document from scratch.
2. Understand the structure of an HTML5 document.
3. Use semantic HTML elements instead of unnecessary
   generic containers.
4. Implement descriptive image alternative text.
5. Create meaningful internal navigation links.
6. Practice Git version control.
7. Publish project files through GitHub.

## 3. Project Structure

```text
plp-webdev-week1/
│
├── index.html
├── README.md
│
└── images/
    └── profile.jpg
```

## 4. Features Implemented

### Semantic HTML5
The webpage uses:
- `<header>` for introductory content.
- `<nav>` for website navigation.
- `<main>` for primary content.
- `<section>` for organized topics.
- `<article>` for individual project descriptions.
- `<figure>` and `<figcaption>` for the profile image.
- `<footer>` for closing information.

### Accessibility
- Descriptive image alt text.
- Meaningful navigation labels.
- Logical heading hierarchy.
- Descriptive hyperlinks.
- Appropriate HTML language declaration.

### Document Metadata
- HTML5 document declaration.
- Character encoding.
- Responsive viewport configuration.
- Descriptive page title.
- Search engine description.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| Git | Version control |
| GitHub | Code hosting and collaboration |
| VS Code | Code editing |

## 6. How to Run the Project

Clone the repository:

```bash
git clone https://github.com/abdirizakhassan70-netizen/plp-webdev-week1.git
```

Navigate into the project folder:

```bash
cd plp-webdev-week1
```

Open `index.html` in a modern web browser.

Alternatively, open the project folder in Visual Studio Code.

## 7. Git and GitHub Workflow

The following Git commands are used to manage
and publish the project:

```bash
git add .
git commit -m "Complete Week 1 HTML assignment"
git push origin main
```

## 8. Learning Outcomes

Through this assignment, I have practiced:

- Building a webpage using HTML5.
- Understanding semantic HTML elements.
- Creating accessible website content.
- Organizing files and project directories.
- Using Git to track changes.
- Publishing source code on GitHub.

## 9. Future Improvements

In future projects, I plan to:

- Add CSS for professional webpage styling.
- Introduce JavaScript for interactivity.
- Improve responsive design for mobile devices.
- Develop more advanced web applications.
- Publish live projects using GitHub Pages.

## 10. Author

**Abdirizak Hassan**

Power Learn Project (PLP) Student

GitHub: https://github.com/abdirizakhassan70-netizen

---

*Learning. Building. Innovating.*

**My First Web Development Project – Week 1**
# PLP Web Development – Week 1 Assignment

## My First Web Page

### Student Information
- **Name:** Abdirizak Hassan
- **Program:** Power Learn Project (PLP)
- **Module:** Web Development
- **Week:** 1
- **Repository:** plp-webdev-week1
- **Technologies:** HTML5, Git and GitHub

---

## 1. Project Overview

This repository contains my Week 1 Web Development
assignment for the Power Learn Project (PLP).

The project demonstrates my understanding of
HTML fundamentals, semantic webpage development,
accessibility principles, and version control
using Git and GitHub.

The objective is to create a structured,
accessible, and meaningful personal webpage
using HTML5.

## 2. Project Objectives

The main objectives of this assignment are to:

1. Create a complete HTML document from scratch.
2. Understand the structure of an HTML5 document.
3. Use semantic HTML elements instead of unnecessary
   generic containers.
4. Implement descriptive image alternative text.
5. Create meaningful internal navigation links.
6. Practice Git version control.
7. Publish project files through GitHub.

## 3. Project Structure

```text
plp-webdev-week1/
│
├── index.html
├── README.md
│
└── images/
    └── profile.jpg
```

## 4. Features Implemented

### Semantic HTML5
The webpage uses:
- `<header>` for introductory content.
- `<nav>` for website navigation.
- `<main>` for primary content.
- `<section>` for organized topics.
- `<article>` for individual project descriptions.
- `<figure>` and `<figcaption>` for the profile image.
- `<footer>` for closing information.

### Accessibility
- Descriptive image alt text.
- Meaningful navigation labels.
- Logical heading hierarchy.
- Descriptive hyperlinks.
- Appropriate HTML language declaration.

### Document Metadata
- HTML5 document declaration.
- Character encoding.
- Responsive viewport configuration.
- Descriptive page title.
- Search engine description.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| Git | Version control |
| GitHub | Code hosting and collaboration |
| VS Code | Code editing |

## 6. How to Run the Project

Clone the repository:

```bash
git clone https://github.com/abdirizakhassan70-netizen/plp-webdev-week1.git
```

Navigate into the project folder:

```bash
cd plp-webdev-week1
```

Open `index.html` in a modern web browser.

Alternatively, open the project folder in Visual Studio Code.

## 7. Git and GitHub Workflow

The following Git commands are used to manage
and publish the project:

```bash
git add .
git commit -m "Complete Week 1 HTML assignment"
git push origin main
```

## 8. Learning Outcomes

Through this assignment, I have practiced:

- Building a webpage using HTML5.
- Understanding semantic HTML elements.
- Creating accessible website content.
- Organizing files and project directories.
- Using Git to track changes.
- Publishing source code on GitHub.

## 9. Future Improvements

In future projects, I plan to:

- Add CSS for professional webpage styling.
- Introduce JavaScript for interactivity.
- Improve responsive design for mobile devices.
- Develop more advanced web applications.
- Publish live projects using GitHub Pages.

## 10. Author

**Abdirizak Hassan**

Power Learn Project (PLP) Student

GitHub: https://github.com/abdirizakhassan70-netizen

---

*Learning. Building. Innovating.*

**My First Web Development Project – Week 1**
3. GitHub publishing commands
Open the VS Code terminal inside your plp-webdev-week1 project folder.
Run these commands one by one:

# Initialize Git
git init

# Add all project files
git add .

# Commit your work
git commit -m "Complete Week 1 semantic HTML assignment"

# Set the main branch
git branch -M main

# Connect your GitHub repository
git remote add origin https://github.com/abdirizakhassan70-netizen/plp-webdev-week1.git

# Push your files to GitHub
git push -u origin main
