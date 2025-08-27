# GitHelper

GitHelper is a CLI tool to simplify git workflows:

- Normal add/commit/push
- Merge feature branches into main-dev branch with autocomplete and conflict handling
- Returns to feature branch automatically
- Sudo detection with one-time password per session

## Installation

```bash
# Clone repo
git clone https://github.com/yourusername/githelper.git
cd githelper/bin
chmod +x githelper
sudo mv githelper /usr/local/bin/

