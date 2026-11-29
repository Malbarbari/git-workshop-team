# Contribution Guide

## Step 1 — Fork this repository

Click the Fork button on GitHub to create your own copy.

## Step 2 — Clone your fork

```bash
git clone https://github.com/YOUR-USERNAME/git-workshop-team.git
cd git-workshop-team
```

## Step 3 — Create a branch

```bash
git switch -c add-YOUR-USERNAME
```

## Step 4 — Add your contribution

Create a file inside the `contributors` directory named `YOUR-USERNAME.md`.

Include the following information:

- Name
- GitHub username
- Field of study
- Technical interests
- What you learned from this workshop

## Step 5 — Commit your changes

```bash
git add contributors/YOUR-USERNAME.md
git commit -m "Add YOUR-USERNAME contribution"
```

## Step 6 — Push your branch

```bash
git push -u origin add-YOUR-USERNAME
```

## Step 7 — Open a pull request

Open your fork on GitHub and create a pull request targeting the main branch of the original repository.

## Rules

- Only create or edit your own contributor file.
- Use your GitHub username as the filename.
- Do not modify other contributors' files.
- Do not include passwords or sensitive information.
- Use meaningful commit messages.