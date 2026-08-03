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

# 2. CodeRabbit CLI

curl -fsSL https://cli.coderabbit.ai/install.sh | sh   # drops a self-contained binary in ~/.local/bin
//exec $SHELL                                            # or add ~/.local/bin to PATH
coderabbit auth login                                  # browser/device flow (free tier works, rate-limited)
coderabbit auth status

// For CodeRabbit open the given URL and select GitHub Cloud > GitHub. Seelct your own user as the "organization". Copy and Paste the given token.

Run it against local changes:

cd ~/my-repo
coderabbit review                          # reviews working tree + branch changes vs the default base
coderabbit review --base-commit <sha>      # explicit base (0.7.x syntax)
coderabbit review --base main              # branch-name base

```
ubuntu@miniohq-worker:~/github/allanrogerr/aistor$ curl -fsSL https://cli.coderabbit.ai/install.sh | sh

            ____          _      ____       _     _     _ _
  (\_/)    / ___|___   __| | ___|  _ \ __ _| |__ | |__ (_) |_
  ( •_•)  | |   / _ \ / _` |/ _ \ |_) / _` | '_ \| '_ \| | __|
   />[_]  | |__| (_) | (_| |  __/  _ < (_| | |_) | |_) | | |_
           \____\___/ \__,_|\___|_| \_\__,_|_.__/|_.__/|_|\__|


[INFO] Platform: linux-x64
[INFO] Install dir: /home/ubuntu/.local/bin
[INFO] Version: 0.7.1
[INFO] Downloading CodeRabbit CLI...
[INFO] Installing to /home/ubuntu/.local/bin/coderabbit
[SUCCESS] Installation verified
[SUCCESS] Installation complete

[AUTH] Sign in to CodeRabbit
[AUTH] Connect your account now so the CLI is ready for reviews.
[AUTH] You can skip this and run 'coderabbit auth login' later.
[AUTH] Start browser sign-in now? [Y/n] Y

[INFO] Opening CodeRabbit sign-in...

[AUTH] ----------------------------------------

CodeRabbit CLI Authentication

CodeRabbit login fallback URL: https://app.coderabbit.ai/login?client=cli&state=123&redirect_uri=coderabbit-cli%3A%2F%2Fauth-callback&git_remote_owner=poornas

If automatic sign-in does not finish, paste the fallback token or callback here: Y29kZXJhY...
✓ Sign-in callback received                                                     
✓ Account loaded                                                                

Authentication successful. Welcome allanrogerr

[AUTH] ----------------------------------------

Next steps
  1. Run 'coderabbit review' from a git repository

Try these commands:
  coderabbit --help          # Show modes and commands
  coderabbit review          # Review local changes
  coderabbit review --agent  # Emit structured findings for agents
  coderabbit stats           # Show review statistics
  coderabbit update          # Update the CLI

Tip: Use 'cr' as a short alias for 'coderabbit'
```

Gotchas:
- Free-tier rate limits are per account and reset hourly-ish; a "review paused / rate limit" message mid-run means wait, not reinstall.

# 3. Smoke-test the pair

cd ~/my-repo && git checkout -b probe && echo 'x := 1' >> main.go
coderabbit review --base main
GH_TOKEN=$(gh auth token) copilot --prompt "Review the uncommitted diff in this repo" \
  --add-dir . --allow-all-tools --silent --no-color

If both produce findings on the junk edit, the setup is reproducing what this box runs — including the cross-agent dual-review pattern from the validation run, where each CLI reads the other's findings file from a shared (non-hidden) directory.