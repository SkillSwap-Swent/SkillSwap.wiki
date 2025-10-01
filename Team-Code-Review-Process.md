# 📝 Team Code Review Process

This page defines our **team standards for code reviews**.  
The goal is to ensure **quality, consistency, maintainability, and security** across our projects, while keeping reviews constructive and collaborative.  

---

## 🌱 Branch Naming Convention

- **New feature** → `feature/feature-[name]`  
- **Bugfix** → `bugfix/issue-[number]`  
- **Review functionality** → `review/review-[functionality]-[name]`  
- **Refactor** → `refactor/refactor-[whatLabel]-[name]`  

---

## 🚀 Pull Request Review Template

Each Pull Request (PR) should include the following information:  

### What  
Clearly define the **goal of the PR** (feature, bugfix, refactor, etc.).  

### What Label  
Choose one main label:  
- `new feature`  
- `review functionality`  
- `performance`  
- `reliability`  
- `maintainability`  
- `security`  
- `refactor`  

### Description  
Summarize **what has been done** in a few lines. Provide context for the review.  

### Warnings  
Note any **tricky parts, risks, or potential pitfalls** (e.g., concurrency edge cases, API instability, complex logic).  

---

## 🔍 Code Review Process

When reviewing code, follow this format for each issue:  

### Format
- **Prefix**  
- **Header Description**  
- **Description**  

### Prefix Types
- **Question** → General clarification  
- **Bug** → Unintentional behavior  
- **Security** → Security vulnerability  
- **ChangeRequest** → Must be fixed before merge  
- **DependencyIssue** → Incorrect or risky dependency usage  

### Example
- **Prefix**: *ChangeRequest*  
- **Header Description**: Missing input validation  
- **Description**: The function does not validate user input, which can cause crashes. This must be fixed to ensure reliability.  

---

## ✅ Review Outcomes

After completing the review, the reviewer must select a **decision**:  

- **Approve** → Ready to merge  
- **Approve with comments** → Mergeable, but improvements suggested  
- **Request changes** → Must be fixed before merge  
- **Reject** → Major flaws, PR should not be merged  

### Justification
- Provide **quantitative metrics** (e.g., *3 security issues, 1 bug*).  
- Provide an **overall sentiment** (e.g., *Code is structured well, but error handling needs work*).  

### Warnings
List items the author should **keep in mind for future PRs** (e.g., better test coverage, avoiding global state, documenting APIs).  

### Remerciement
Always thank the author for their contribution. Example:  
> "Thanks for the PR, great work on improving maintainability!"  

### Proposal
Optional: suggest **improvements for processes, tools, or practices** for future PRs.  

---

## 🔗 Communication Protocol for Complex Merges

For **complex merges** or **conflict-prone branches**:  
- Two members must handle the merge together:  
  1. The **PR author** (who wants to merge).  
  2. The **most affected team member** by the merge.  
- This must be done **in person or via Discord** with screen sharing.  
- A **short summary of conflict resolutions** must be added to the PR comments.  

---

## ⚖️ Principles

- Be **constructive** → Never criticize without explaining why.  
- Be **specific** → Point to exact code sections.  
- Be **consistent** → Always use the lint format.  
- Be **respectful** → Reviews are about improving code, not judging people.  

---

📌 This process ensures that code reviews are **clear, fair, and collaborative**, while maintaining high standards of **quality, security, and maintainability**.
