# GitHelper

GitHelper is a CLI tool to simplify git workflows:

- Normal add/commit/push
- Merge feature branches into main-dev branch with autocomplete and conflict handling
- Returns to feature branch automatically
- Sudo detection with one-time password per session

## Installation by cloning repo 

```bash
# Clone repo
git clone https://github.com/yourusername/githelper.git
cd githelper/bin
chmod +x githelper
sudo mv githelper /usr/local/bin/


## Installation by URL

# Run the below commands on terminal

```
curl -o githelper https://raw.githubusercontent.com/prabhjotsingh2011/githelper/main/bin/githelper
chmod +x githelper
sudo mv githelper /usr/local/bin/
```


## After Installation steps:
# Add env variables by running following commands

```
githelper config set-username "<YOUR_GITHUB_USERNAME>"
```

```
githelper config set-token "<YOUR_GITHUB_TOKEN>"
```

```
githelper config set-main-branch "<MAIN_DEV_BRANCH>"
```


