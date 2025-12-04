# test-repo

This is a test repository.

## Getting Started

This repository is ready to be connected to GitHub.

## Connecting to GitHub

To connect this repository to GitHub:

1. **Create a new repository on GitHub** (if you haven't already):
   - Go to https://github.com/new
   - Create a new repository (you can name it `test-repo` or any name you prefer)
   - **Do NOT** initialize it with a README, .gitignore, or license (since this repo already exists)

2. **Add the GitHub remote**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/test-repo.git
   ```
   (Replace `YOUR_USERNAME` with your GitHub username)

3. **Push your code**:
   ```bash
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git push -u origin main
   ```

## Installing Claude Code GitHub App

This repository is already configured with the Claude Code GitHub Actions workflow. To complete the setup:

### Step 1: Install the Claude GitHub App

1. Visit the [Claude GitHub App page](https://github.com/apps/claude)
2. Click **"Install"**
3. Choose the repositories you want to grant access to (select this repository)

### Step 2: Add Your Anthropic API Key

1. Navigate to your repository on GitHub
2. Go to **Settings** > **Secrets and variables** > **Actions**
3. Click **"New repository secret"**
4. Name it `ANTHROPIC_API_KEY`
5. Paste your Anthropic API key as the value
6. Click **"Add secret"**

### Step 3: Push the Workflow File

The workflow file (`.github/workflows/claude.yml`) is already created in this repository. After pushing to GitHub, the integration will be active.

### Step 4: Using Claude in Your Repository

Once set up, you can:
- Mention `@claude` in pull request comments to get AI-powered code assistance
- The workflow will automatically run on pull requests (opened, synchronized, or reopened)

### Alternative: Using Claude Code CLI

You can also use the Claude Code CLI for a streamlined setup:

```bash
npm install -g @anthropic-ai/claude-code
claude-code install-github-app
```

This command will guide you through installing the GitHub App and configuring the necessary secrets.

### Resources

- [Claude Code GitHub Actions Documentation](https://docs.claude.com/s/claude-code-github-actions)
- [Claude Code Quickstart](https://docs.claude.com/en/docs/claude-code/quickstart)

