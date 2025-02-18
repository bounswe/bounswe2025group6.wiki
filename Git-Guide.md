# 🚀 Git Guide & Best Practices

## 📌 Introduction  

---
## 📜 Git History 


---
## 🎉 Git Fun Facts

---

# 🛠 1️⃣ Setting Up Git  

## 🔹 Install Git  
Check if Git is installed:  
```bash
git --version
```
If Git is not installed, download it:  
- **Windows**: [Git for Windows](https://git-scm.com/download/win)  
- **Mac**: Install via Homebrew  
  ```bash
  brew install git
  ```
- **Linux**: Install via package manager  
  ```bash
  sudo apt install git  # Debian-based
  sudo yum install git  # Red Hat-based
  ```

## 🔹 Configure Git for the First Time  
Set up your **username** and **email** (important for commits):  
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```
Verify configuration:  
```bash
git config --list
```

---

# 📄 2️⃣ Essential Git Commands  

| Command | Description | Example |

---

# 🌿 3️⃣ Working with Branches  

## 🔹 Creating a New Branch  
```bash
git branch feature-branch
```
Switch to the new branch:  
```bash
git checkout feature-branch
```
Shortcut (create + switch in one command):  
```bash
git checkout -b feature-branch
```

## 🔹 Deleting a Branch  
After merging, remove the branch:  
```bash
git branch -d feature-branch
```

---

# 🔄 4️⃣ Merging & Rebasing  

## 🔹 Merging a Branch  
```bash
git checkout main
git merge feature-branch
```

## 🔹 Handling Merge Conflicts  
1. Git marks conflicts in the affected files.  
2. **Manually resolve the conflicts** in the code.  
3. Add the resolved files:  
   ```bash
   git add filename
   ```
4. Complete the merge:  
   ```bash
   git commit -m "Resolved merge conflicts"
   ```

## 🔹 Rebasing a Branch  
To **move** feature branch commits on top of `main`:  
```bash
git checkout feature-branch
git rebase main
```
If conflicts occur, resolve them, then continue:  
```bash
git rebase --continue
```

---

# ⚠ 5️⃣ Undoing Changes  

## 🔹 Undo the Last Commit (Keep Changes)  
```bash
git reset --soft HEAD~1
```

## 🔹 Undo Last Commit (Discard Changes)  
```bash
git reset --hard HEAD~1
```

## 🔹 Revert a Specific Commit  
```bash
git revert commit-hash
```

---

# ⚡ 6️⃣ Git Best Practices  

✔ **Write Meaningful Commit Messages**  
Example:  
✅ `"Fixed login issue in user authentication"`  
❌ `"Update file"`

✔ **Pull Before You Push**  
Always pull the latest changes before pushing new commits:  
```bash
git pull origin main
```

✔ **Use Branches for Features & Fixes**  
Always work on a separate feature branch:  
```bash
git checkout -b feature-new-ui
```

✔ **Write Good Pull Requests**  
- Clearly explain what the changes do.  
- Attach screenshots if needed.  
- Assign reviewers before merging.

---

# 🔍 7️⃣ Additional Resources  

📖 **Official Git Documentation**: [https://git-scm.com/doc](https://git-scm.com/doc)  
📖 **GitHub Documentation**: [https://docs.github.com/en](https://docs.github.com/en)  
📖 **Git Cheatsheet (PDF)**: [https://education.github.com/git-cheat-sheet-education.pdf](https://education.github.com/git-cheat-sheet-education.pdf)  

---

# 🎯 Next Steps  
1️⃣ Review this guide and apply these Git practices.  
2️⃣ Each team member should add **at least one additional Git topic or tip**.  
