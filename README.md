# Git Command Cheat Sheet

---

## 1. Clone a Repository

* **Command:**
  ```bash
  git clone <repository-url>
  ```
* **Description:** Downloads a project from GitHub (or any remote Git host) to your local computer.

---

## 2. Check Current Status

* **Command:**
  ```bash
  git status
  ```
* **Description:** Shows changed, staged, or untracked files in your working directory.

---

## 3. Add Files to Staging Area

* **Add a specific file:**
  ```bash
  git add <filename>
  ```
* **Add all files:**
  ```bash
  git add .
  ```
* **Description:** Prepares files to be included in the next commit.

---

## 4. Commit Changes

* **Command:**
  ```bash
  git commit -m "Your commit message"
  ```
* **Description:** Saves your staged changes permanently with a descriptive message.

---

## 5. Push to GitHub

* **Command:**
  ```bash
  git push
  ```
* **Description:** Uploads your local commits to the remote repository (e.g., GitHub).

---

## 6. Create a New Branch

* **Command:**
  ```bash
  git checkout -b <branchname>
  ```
* **Description:** Creates a new branch and switches your working directory to it immediately.

---

## 7. Switch to an Existing Branch

* **Command:**
  ```bash
  git checkout <branchname>
  ```
* **Description:** Moves your working directory to another existing branch.

---

## 8. See All Branches

* **Command:**
  ```bash
  git branch
  ```
* **Description:** Lists all local branches in the repository.

---

## 9. Delete a Branch

* **Command:**
  ```bash
  git branch -d <branchname>
  ```
* **Description:** Deletes a branch locally (safely, if merged).

---

## 10. Pull Latest Code

* **Command:**
  ```bash
  git pull
  ```
* **Description:** Fetches and merges the latest changes from the remote repository into your local branch.
