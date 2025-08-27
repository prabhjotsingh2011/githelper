# GitHelper

**GitHelper** is a CLI tool to simplify Git workflows:

- Normal add/commit/push  
- Merge feature branches into the main-dev branch with autocomplete and conflict handling  
- Automatically returns to the original feature branch after merge  
- Sudo detection with one-time password per session  

---

## Installation

### 1️⃣ By Cloning the Repo

```bash
# Clone the repository
git clone https://github.com/prabhjotsingh2011/githelper.git

# Go to the script directory
cd githelper/bin

# Make the script executable
chmod +x githelper

# Move it to a directory in your PATH
sudo mv githelper /usr/local/bin/
```

## Download the script directly from GitHub
```bash
curl -o githelper https://raw.githubusercontent.com/prabhjotsingh2011/githelper/main/bin/githelper

chmod +x githelper

sudo mv githelper /usr/local/bin/
```

## After Installation steps
```bash
# Set GitHub username
githelper config set-username "<YOUR_GITHUB_USERNAME>"

# Set GitHub personal access token (PAT)
githelper config set-token "<YOUR_GITHUB_PERSONAL_ACCESS_TOKEN>"

# Set your main-dev branch
githelper config set-main-branch "<MAIN_DEV_BRANCH>"
```
