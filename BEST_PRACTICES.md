# GitHub Best Practices

This guide covers best practices for using GitHub effectively in your projects and collaborations.

## Repository Management

### 1. Use a Clear Repository Structure
Organize your repository with a logical folder structure:

```
my-project/
├── .github/          # GitHub-specific files (workflows, issue templates)
├── docs/             # Documentation
├── src/              # Source code
├── tests/            # Test files
├── .gitignore        # Files to ignore
├── README.md         # Project overview
├── LICENSE           # License information
└── CONTRIBUTING.md   # Contribution guidelines
```

### 2. Write a Comprehensive README
Your README should include:
- Project title and description
- Installation instructions
- Usage examples
- Contributing guidelines
- License information
- Contact information or links to documentation

**Example README structure:**
```markdown
# Project Name

Brief description of what this project does.

## Installation

\`\`\`bash
npm install my-project
\`\`\`

## Usage

\`\`\`javascript
const myProject = require('my-project');
myProject.doSomething();
\`\`\`

## Contributing

Please read CONTRIBUTING.md for details.

## License

This project is licensed under the MIT License - see LICENSE file.
```

### 3. Choose an Appropriate License
- Add a LICENSE file to clarify how others can use your code
- Popular licenses: MIT, Apache 2.0, GPL, BSD
- Use [choosealicense.com](https://choosealicense.com) if unsure

### 4. Use .gitignore Effectively
Exclude files that shouldn't be in version control:
- Dependencies (node_modules, vendor, etc.)
- Build artifacts (dist, build, *.exe, *.o)
- IDE-specific files (.idea, .vscode, *.swp)
- Sensitive data (.env, secrets.yml, *.key)
- OS-specific files (.DS_Store, Thumbs.db)

**Example .gitignore:**
```
# Dependencies
node_modules/
vendor/

# Build output
dist/
build/
*.exe

# Environment files
.env
.env.local

# IDE
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db
```

## Branching Strategy

### 1. Adopt a Branching Model
Popular models:
- **GitHub Flow**: Simple, feature-branch workflow
- **Git Flow**: More structured with develop, release, and hotfix branches
- **Trunk-based Development**: Short-lived feature branches

### 2. Use Descriptive Branch Names
Follow a naming convention:
```
feature/add-user-authentication
bugfix/fix-login-error
hotfix/security-patch
docs/update-readme
```

### 3. Keep Branches Short-lived
- Merge feature branches frequently
- Delete branches after merging
- Avoid long-running feature branches that diverge significantly

### 4. Protect Important Branches
Configure branch protection rules for `main`/`master`:
- Require pull request reviews
- Require status checks to pass
- Enforce linear history
- Restrict who can push

## Commit Best Practices

### 1. Write Clear Commit Messages
Follow the conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no code change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add password reset functionality

fix(api): handle null response from user endpoint

docs: update installation instructions in README

refactor(utils): simplify date formatting function
```

### 2. Make Atomic Commits
- Each commit should represent one logical change
- Don't mix unrelated changes in a single commit
- Makes it easier to review and revert if needed

### 3. Commit Often
- Commit completed work frequently
- Don't wait until you have massive changes
- Easier to track progress and debug issues

### 4. Don't Commit Sensitive Data
- Never commit passwords, API keys, or secrets
- Use environment variables instead
- Add sensitive files to .gitignore
- If accidentally committed, remove from history and rotate credentials

## Pull Request Best Practices

### 1. Keep Pull Requests Small and Focused
- Easier to review
- Faster to merge
- Lower risk of introducing bugs
- Aim for changes under 400 lines when possible

### 2. Write Descriptive PR Titles and Descriptions
Include:
- What changes were made
- Why the changes were necessary
- Any related issues (e.g., "Fixes #123")
- Testing instructions
- Screenshots for UI changes

**Example PR description:**
```markdown
## Summary
Adds user authentication using JWT tokens.

## Changes
- Implemented login and registration endpoints
- Added JWT token generation and validation
- Created authentication middleware

## Testing
1. Register a new user at /api/register
2. Login with credentials at /api/login
3. Access protected route with token

Fixes #45
```

### 3. Request Reviews from the Right People
- Tag relevant team members
- Request reviews from domain experts
- Use code owners for automatic review assignments

### 4. Respond to Review Comments
- Address all comments or explain why not
- Mark conversations as resolved when addressed
- Thank reviewers for their time and feedback

### 5. Use Draft Pull Requests
- Open draft PRs for work in progress
- Gather early feedback without requesting formal review
- Convert to ready for review when complete

## Code Review Best Practices

### For Reviewers

1. **Be constructive and respectful**
   - Focus on the code, not the person
   - Suggest improvements, don't just criticize
   - Use questions to encourage discussion

2. **Review promptly**
   - Aim to review within 24 hours
   - Unblock teammates quickly
   - Provide interim updates if detailed review will take time

3. **Check for:**
   - Correctness and logic errors
   - Code style and consistency
   - Test coverage
   - Security vulnerabilities
   - Performance issues
   - Documentation updates

4. **Provide specific feedback**
   - Point to exact lines of code
   - Suggest alternatives when possible
   - Explain the reasoning behind comments

### For Authors

1. **Make reviewer's job easy**
   - Keep PRs small and focused
   - Provide context in the description
   - Self-review before requesting review

2. **Don't take feedback personally**
   - Reviews are about code quality
   - Learn from suggestions
   - Ask questions if unclear

3. **Test your changes**
   - Ensure all tests pass
   - Add new tests for new functionality
   - Test edge cases

## Issue Management

### 1. Use Issue Templates
Create templates for:
- Bug reports
- Feature requests
- Questions

### 2. Label Issues Consistently
Use labels to categorize:
- `bug`, `enhancement`, `documentation`
- `good first issue`, `help wanted`
- `priority: high`, `priority: low`
- `blocked`, `in progress`, `ready for review`

### 3. Link Issues to Pull Requests
- Use keywords: "Fixes #123", "Closes #456", "Resolves #789"
- Automatically closes issues when PR is merged
- Maintains clear project history

### 4. Keep Issues Updated
- Update status regularly
- Close issues when resolved
- Provide context for why issues are closed

## Security Best Practices

### 1. Enable Security Features
- Turn on Dependabot alerts
- Enable secret scanning
- Use code scanning with CodeQL
- Review security advisories regularly

### 2. Keep Dependencies Updated
- Update dependencies regularly
- Review security advisories for dependencies
- Use automated tools like Dependabot
- Test after updating dependencies

### 3. Handle Security Issues Privately
- Use GitHub Security Advisories for vulnerabilities
- Don't discuss security issues publicly until fixed
- Coordinate disclosure with maintainers

### 4. Use Environment Variables
```javascript
// ❌ Bad - hardcoded secrets
const apiKey = 'sk_live_abc123';

// ✅ Good - use environment variables
const apiKey = process.env.API_KEY;
```

## Documentation Best Practices

### 1. Keep Documentation Up to Date
- Update docs with code changes
- Review documentation in pull requests
- Use documentation as part of definition of done

### 2. Write for Your Audience
- Beginners need more context and examples
- Experienced users want quick reference
- Provide both tutorials and API documentation

### 3. Use Markdown Effectively
- Use headers for hierarchy
- Include code examples with syntax highlighting
- Add images and diagrams when helpful
- Use tables for structured data

### 4. Document APIs
For each function/endpoint, include:
- Purpose and behavior
- Parameters and types
- Return values
- Example usage
- Error conditions

## Collaboration Best Practices

### 1. Communicate Effectively
- Be clear and concise
- Use @ mentions to notify specific people
- Use emoji for tone (👍, 🎉, 🤔)
- Respond to questions and comments promptly

### 2. Use GitHub Projects
- Track work progress
- Organize issues and PRs
- Visualize workflow
- Set milestones for releases

### 3. Establish Team Conventions
Document:
- Branching strategy
- Commit message format
- Code style guidelines
- Review process
- Release process

### 4. Be Welcoming to Contributors
- Provide clear contributing guidelines
- Respond to issues and PRs promptly
- Thank contributors for their work
- Help new contributors get started

## Performance Best Practices

### 1. Keep Repository Size Manageable
- Don't commit large binary files
- Use Git LFS for large files if necessary
- Clean up old branches regularly
- Archive inactive repositories

### 2. Optimize CI/CD Workflows
- Cache dependencies
- Run tests in parallel
- Use matrix builds efficiently
- Only run necessary checks

### 3. Use .gitattributes
- Specify how files should be handled
- Set merge strategies for specific files
- Configure line endings consistently

## Continuous Integration Best Practices

### 1. Run Tests Automatically
- Run tests on every push and pull request
- Fail builds if tests don't pass
- Maintain high test coverage

### 2. Automate Code Quality Checks
- Use linters (ESLint, Pylint, etc.)
- Run code formatters (Prettier, Black, etc.)
- Check for security vulnerabilities
- Enforce code coverage thresholds

### 3. Deploy Automatically
- Auto-deploy to staging on merge to develop
- Auto-deploy to production on release
- Use feature flags for gradual rollouts
- Implement rollback procedures

## Summary Checklist

Before pushing code, ensure:
- [ ] Code follows project style guidelines
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] Commit messages are clear and descriptive
- [ ] No sensitive data is included
- [ ] .gitignore is properly configured
- [ ] Changes are in a feature branch
- [ ] Pull request description is complete
- [ ] Reviewers are assigned

## Resources

- [GitHub Guides](https://guides.github.com)
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [Conventional Commits](https://www.conventionalcommits.org)
- [Semantic Versioning](https://semver.org)
