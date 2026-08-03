# 0. Prerequisites

sudo apt-get update && sudo apt-get install -y git curl
## Node.js >= 22 (needed for the Copilot CLI npm package)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt-get install -y nodejs
## gh CLI (easiest way to mint tokens for Copilot)
sudo apt-get install -y gh

# 1. GitHub Copilot CLI

npm install -g @github/copilot     # installs the `copilot` binary
gh auth login                      # browser/device flow; the account needs an active Copilot subscription
e.g.
```
ubuntu@allan-worker:~$ gh auth login
? What account do you want to log into? GitHub.com
? What is your preferred protocol for Git operations on this host? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Paste an authentication token
Tip: you can generate a Personal Access Token here https://github.com/settings/tokens
The minimum required scopes are 'repo', 'read:org', 'workflow'.
? Paste your authentication token: 

ubuntu@allan-worker:~$ gh auth login
? What account do you want to log into? GitHub.com
? What is your preferred protocol for Git operations on this host? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: E331-1D28
Press Enter to open github.com in your browser... 
! Failed opening a web browser at https://github.com/login/device
  exec: "xdg-open,x-www-browser,www-browser,wslview": executable file not found in $PATH
  Please try entering the URL in your browser manually
✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
! Authentication credentials saved in plain text
✓ Logged in as allanrogerr
```

Run it:

## Interactive session in a repo
mkdir -p ~/github/allanrogerr && cd ~/github/allanrogerr && git clone https://github.com/poornas/aistor.git
$ Invoke copilot
cd aistor && git checkout fix-policy-delete-ldap-inuse && copilot

## Headless one-shot (the shape used for automated reviews)
GH_TOKEN=$(gh auth token) copilot \
  --prompt "Review the diff of HEAD~1..HEAD in this repo; cite file:line for every finding" \
  --add-dir ~/my-repo \
  --allow-all-tools --silent --no-color

Auth precedence: COPILOT_GITHUB_TOKEN → GH_TOKEN → GITHUB_TOKEN, else its own /login flow.

Gotchas:
- --allow-all-tools is mandatory headless — without it the process blocks waiting for a permission prompt.
- Access denied by policy settings means the org/subscription has Copilot CLI disabled — it's an account-level wall, not an install problem.
- Quota errors still exit 0. Test stdout, not the return code: probe with copilot --prompt "Reply with exactly: OK" --silent and check the output says OK, not "exceeded your monthly quota".
- It can't read hidden dot-directories or /tmp — stage any files you want it to read in a plain $HOME subdirectory and pass --add-dir.