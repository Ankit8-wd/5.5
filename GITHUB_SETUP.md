# How to Create GitHub Repository "5.5"

To create a GitHub repository and push your code, follow these steps:

## Step 1: Create Repository on GitHub

1. Go to https://github.com/new
2. Fill in the repository details:
   - **Repository name**: `5.5`
   - **Description**: `REST API with GET, POST, PUT, PATCH, DELETE methods`
   - **Visibility**: Choose Public or Private
   - **DO NOT initialize** with README, .gitignore, or license (we already have them)
3. Click "Create repository"

## Step 2: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Run these in your project folder:

```bash
# If you haven't configured git globally, do this first:
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Add GitHub as remote origin
git remote add origin https://github.com/YOUR_USERNAME/5.5.git

# Rename branch to main (if needed)
git branch -M main

# Push code to GitHub
git push -u origin main
```

## Step 3: Verify

Visit `https://github.com/YOUR_USERNAME/5.5` to see your repository!

## Using GitHub CLI (Alternative)

If you have `gh` installed, you can create the repo with:

```bash
gh repo create 5.5 --description "REST API with GET, POST, PUT, PATCH, DELETE methods" --source=. --remote=origin --push
```

## Running the Project

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the server:
   ```bash
   npm start
   ```

3. Open http://localhost:3000 in your browser

---

**Note**: Make sure to replace `YOUR_USERNAME` with your actual GitHub username.
