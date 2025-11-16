# GitHub Examples and Exercises

This guide provides practical examples and exercises to help you practice and master GitHub skills.

## Example 1: Creating Your First Repository

### Steps:
1. Click the "+" icon in the top right of GitHub
2. Select "New repository"
3. Name it `hello-world`
4. Add a description: "My first GitHub repository"
5. Choose "Public"
6. Check "Add a README file"
7. Click "Create repository"

### Exercise:
Create a repository for a personal project and:
- Add a descriptive README
- Choose an appropriate license
- Add a .gitignore file for your project type

## Example 2: Making Your First Commit

### Using GitHub Web Interface:
```markdown
1. In your repository, click "Add file" → "Create new file"
2. Name the file: index.html
3. Add content:
   <!DOCTYPE html>
   <html>
   <head><title>Hello World</title></head>
   <body><h1>Hello, GitHub!</h1></body>
   </html>
4. Scroll down to "Commit new file"
5. Write commit message: "Add index.html homepage"
6. Click "Commit new file"
```

### Using Command Line:
```bash
# Clone your repository
git clone https://github.com/yourusername/hello-world.git
cd hello-world

# Create a new file
echo "# My Project" > index.md

# Stage the file
git add index.md

# Commit with message
git commit -m "Add project documentation"

# Push to GitHub
git push origin main
```

### Exercise:
1. Create three different files in your repository
2. Make separate commits for each file
3. Review your commit history on GitHub

## Example 3: Working with Branches

### Creating and Switching Branches:
```bash
# Create a new branch
git branch feature/add-contact-page

# Switch to the new branch
git checkout feature/add-contact-page

# Or create and switch in one command
git checkout -b feature/add-contact-page

# Make some changes
echo "<h1>Contact Us</h1>" > contact.html

# Commit the changes
git add contact.html
git commit -m "Add contact page"

# Push the branch to GitHub
git push origin feature/add-contact-page
```

### Exercise:
1. Create a branch named `feature/add-about-page`
2. Add an about.html file
3. Commit the change
4. Push the branch to GitHub
5. View the branch on GitHub

## Example 4: Creating a Pull Request

### Steps:
1. After pushing your branch, go to your repository on GitHub
2. Click "Compare & pull request" button
3. Fill in the pull request form:
   - Title: "Add contact page"
   - Description: "This PR adds a contact page with contact information"
4. Click "Create pull request"

### Good PR Description Example:
```markdown
## Summary
Adds a contact page to the website with company contact information.

## Changes
- Created contact.html with contact form
- Added email and phone information
- Styled contact page to match site theme

## Testing
- [ ] Contact form validates email addresses
- [ ] Form submission works correctly
- [ ] Page is responsive on mobile devices

## Screenshots
[Attach screenshots of the new page]

Fixes #42
```

### Exercise:
1. Create a pull request from your feature branch
2. Write a detailed description
3. Request a review (if working with others)
4. Review your own changes before submitting

## Example 5: Code Review

### Reviewing a Pull Request:
```markdown
**Helpful comments:**

✅ "Great work! Consider extracting this logic into a separate function for reusability."

✅ "This looks good. Could we add a test case for when the user input is empty?"

✅ "Minor suggestion: We could use const instead of let here since the value doesn't change."

❌ "This is wrong." (Not helpful - no explanation or suggestion)

❌ "Why did you do it this way?" (Sounds confrontational - better to suggest alternatives)
```

### Exercise:
1. Create a sample pull request in your repository
2. Add inline comments suggesting improvements
3. Practice approving the pull request
4. Merge the pull request

## Example 6: Resolving Merge Conflicts

### When Conflicts Occur:
```bash
# Fetch the latest changes
git fetch origin

# Try to merge
git merge origin/main

# If conflicts occur, Git will show:
# Auto-merging file.txt
# CONFLICT (content): Merge conflict in file.txt
# Automatic merge failed; fix conflicts and then commit the result.

# Open the conflicting file - you'll see:
<<<<<<< HEAD
Your changes
=======
Changes from main
>>>>>>> origin/main

# Resolve by editing the file to keep what you want:
Final merged content

# Stage the resolved file
git add file.txt

# Complete the merge
git commit -m "Resolve merge conflict in file.txt"

# Push the changes
git push origin your-branch
```

### Exercise:
1. Create two branches that modify the same file
2. Merge one branch to main
3. Try to merge the second branch and resolve conflicts
4. Practice using `git status` to check conflict status

## Example 7: Using GitHub Issues

### Creating a Good Bug Report:
```markdown
**Title:** Login button doesn't respond on mobile devices

**Description:**
When using the application on mobile devices (tested on iPhone and Android), 
clicking the login button does not trigger any action.

**Steps to Reproduce:**
1. Open the app on mobile device
2. Navigate to login page
3. Enter credentials
4. Tap the login button
5. Nothing happens

**Expected Behavior:**
User should be logged in and redirected to dashboard.

**Actual Behavior:**
Login button appears unresponsive, no feedback to user.

**Environment:**
- Mobile: iPhone 12, iOS 15.2
- Mobile: Samsung Galaxy S21, Android 12
- Browser: Safari, Chrome Mobile
- App version: 2.1.0

**Screenshots:**
[Attach screenshots]

**Additional Context:**
Login works correctly on desktop browsers.
```

### Creating a Feature Request:
```markdown
**Title:** Add dark mode theme option

**Description:**
Add a dark mode theme to improve user experience in low-light conditions 
and provide user preference options.

**Motivation:**
Many users request dark mode for:
- Reduced eye strain
- Better battery life on OLED screens
- Personal preference

**Proposed Solution:**
- Add toggle switch in settings
- Save user preference in local storage
- Provide dark variants for all UI components

**Alternatives Considered:**
- Auto dark mode based on system preferences
- Multiple theme options (light, dark, high contrast)

**Additional Context:**
Popular competitors have this feature.
```

### Exercise:
1. Create 3 issues in your repository (1 bug, 1 feature, 1 question)
2. Add labels to categorize them
3. Assign them to yourself or collaborators
4. Link related issues together

## Example 8: GitHub Actions Workflow

### Simple CI Workflow:
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm install
    
    - name: Run tests
      run: npm test
    
    - name: Run linter
      run: npm run lint
```

### Exercise:
1. Create a `.github/workflows` directory
2. Add a simple workflow that runs on push
3. Trigger the workflow by making a commit
4. View the workflow run in the Actions tab

## Example 9: Using Git Tags and Releases

### Creating Tags:
```bash
# Create an annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# Push tags to GitHub
git push origin v1.0.0

# Or push all tags
git push origin --tags

# List all tags
git tag

# Delete a tag locally
git tag -d v1.0.0

# Delete a tag remotely
git push origin --delete v1.0.0
```

### Creating a Release on GitHub:
1. Go to your repository on GitHub
2. Click "Releases" in the right sidebar
3. Click "Create a new release"
4. Choose a tag (or create new: v1.0.0)
5. Fill in release title: "Version 1.0.0 - Initial Release"
6. Add release notes describing changes
7. Attach any binary files (if applicable)
8. Click "Publish release"

### Exercise:
1. Create a tag for version 0.1.0
2. Create a release on GitHub
3. Write release notes listing your changes
4. Create version 0.2.0 with new features

## Example 10: Forking and Contributing to Open Source

### Forking a Repository:
1. Navigate to the repository you want to contribute to
2. Click the "Fork" button in the top right
3. Clone your fork:
```bash
git clone https://github.com/yourusername/project-name.git
cd project-name
```

4. Add upstream remote:
```bash
git remote add upstream https://github.com/original-owner/project-name.git
```

5. Keep your fork updated:
```bash
git fetch upstream
git checkout main
git merge upstream/main
```

### Making a Contribution:
```bash
# Create a feature branch
git checkout -b fix/typo-in-readme

# Make your changes
# Edit README.md to fix typos

# Commit the changes
git add README.md
git commit -m "Fix typos in README"

# Push to your fork
git push origin fix/typo-in-readme

# Go to GitHub and create a pull request from your fork
```

### Exercise:
1. Find a beginner-friendly open source project
2. Fork the repository
3. Find an issue labeled "good first issue"
4. Make a small contribution (fix typo, improve docs)
5. Submit a pull request

## Practice Projects

### Project 1: Personal Portfolio Website
- Create a repository for your portfolio
- Add HTML, CSS, and JavaScript files
- Use branches for different features
- Host it using GitHub Pages
- Add a custom domain (optional)

### Project 2: Collaborative Todo App
- Create a todo list application
- Use issues to plan features
- Create branches for each feature
- Make pull requests for code review
- Set up automated testing

### Project 3: Open Source Contribution
- Find a project you use and like
- Read their contributing guidelines
- Start with documentation improvements
- Fix bugs or add small features
- Engage with the community

### Project 4: GitHub Actions CI/CD
- Create a project with automated tests
- Set up GitHub Actions for CI
- Add code quality checks
- Deploy automatically on merge
- Add status badges to README

## Common Git Commands Quick Reference

```bash
# Repository Setup
git init                          # Initialize a new repository
git clone <url>                   # Clone a repository

# Basic Commands
git status                        # Check status
git add <file>                    # Stage changes
git add .                         # Stage all changes
git commit -m "message"           # Commit with message
git push                          # Push to remote
git pull                          # Pull from remote

# Branching
git branch                        # List branches
git branch <name>                 # Create branch
git checkout <branch>             # Switch branch
git checkout -b <branch>          # Create and switch
git merge <branch>                # Merge branch
git branch -d <branch>            # Delete branch

# History
git log                           # View commit history
git log --oneline                 # Compact history
git diff                          # See changes
git show <commit>                 # Show commit details

# Undoing Changes
git checkout -- <file>            # Discard changes
git reset HEAD <file>             # Unstage file
git revert <commit>               # Revert commit
git reset --hard <commit>         # Reset to commit (careful!)

# Remote Repositories
git remote -v                     # List remotes
git remote add <name> <url>       # Add remote
git fetch <remote>                # Fetch changes
git push <remote> <branch>        # Push to remote

# Tagging
git tag                           # List tags
git tag <name>                    # Create tag
git tag -a <name> -m "message"    # Annotated tag
git push origin <tag>             # Push tag
```

## Additional Resources

### Interactive Learning
- [GitHub Skills](https://skills.github.com) - Interactive courses
- [Git-it](https://github.com/jlord/git-it-electron) - Desktop app tutorial
- [Learn Git Branching](https://learngitbranching.js.org) - Visual git tutorial

### Documentation
- [GitHub Docs](https://docs.github.com)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [GitHub Guides](https://guides.github.com)

### Practice Repositories
- [First Contributions](https://github.com/firstcontributions/first-contributions)
- [Hello World](https://guides.github.com/activities/hello-world/)

### Communities
- [GitHub Community Forum](https://github.community)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/git)
- [Reddit r/git](https://reddit.com/r/git)

## Next Steps

After completing these examples and exercises:
1. ✅ Create your own project and apply what you've learned
2. ✅ Contribute to an open source project
3. ✅ Help others learn GitHub
4. ✅ Explore advanced Git features
5. ✅ Automate your workflows with GitHub Actions
6. ✅ Build a portfolio of projects on GitHub

Remember: The best way to learn GitHub is by using it regularly. Start small, practice often, and don't be afraid to experiment!
