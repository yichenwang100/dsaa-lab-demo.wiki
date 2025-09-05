# DSAA-2044 Lab I — Git & GitHub Guide [Here is some change]

Welcome to the Lab I wiki! This page gives you the essentials for using Git and GitHub in our course.

---

## 1. Setup

* Install Git: [[git-scm.com/downloads](https://git-scm.com/downloads)](https://git-scm.com/downloads)
* Create a GitHub account with your HKUST(GZ) email
* Configure Git:

  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "your_email@hkust-gz.edu.cn"
  ```

---

## 2. Basic Workflow

```bash
# clone repo
git clone <repo-url>

# create a branch
git checkout -b feat/my-task

# stage and commit changes
git add .
git commit -m "feat: add my task"

# push branch
git push origin feat/my-task
```

Then open a **Pull Request (PR)** on GitHub.

---

## 3. Collaboration

* **Branches**: each task/feature on its own branch
* **Pull Requests**: submit changes for review before merging
* **Issues**: report bugs or request features
* **Labels & Milestones**: organize tasks and deadlines
* **Project Board**: track progress (To do → In progress → Done)

---

## 4. Example

`hello.py`

```python
print("Hello, DSAA-2044!")
```

Commit and push it on your branch, then open a PR.

---

## 5. Team Submission

By the end of Lab I:

* Form a group of 3
* Submit names, IDs, emails, and repo link to TA

---

Do you want me to keep this wiki **one single page** (all-in-one guide), or split it into multiple wiki pages like *Setup*, *Workflow*, *Collaboration*, *Submission*?![alt](url)
