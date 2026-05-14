# 🖊️ InkPoints

A lightweight text marketplace where users earn and spend points to share and unlock creative content. Built with Go, SQLite, HTMX, and Tailwind CSS — designed to run comfortably on a **512 MB RAM** server.

🔗 **Repository:** [github.com/AivarsSurva/TextExchangeApp](https://github.com/AivarsSurva/TextExchangeApp)

---

## ✨ How It Works

- 🆕 New users start with **1000 points**
- ✍️ **Craft** — write a text with a public preview (Part 1) and locked content (Part 2), then set a price
- 🔍 **Explore** — browse texts from other users; purchase with points to reveal the locked content
- 🏷️ **Sell** — list your own texts on the marketplace at a price you choose
- 📚 **My Texts** — view everything you've written or purchased

---

## 🛠️ Tech Stack

| Layer     | Technology                                      |
|-----------|-------------------------------------------------|
| Backend   | Go 1.23+ (`net/http` standard library)          |
| Database  | SQLite (embedded via `modernc.org/sqlite`)      |
| Frontend  | HTMX + Alpine.js (CDN), Tailwind CSS            |
| Auth      | Bcrypt password hashing, cookie-based sessions  |

---

## ⚙️ Environment Variables

| Variable           | Required | Default        | Description                                              |
|--------------------|----------|----------------|----------------------------------------------------------|
| `INKPOINTS_SECRET` | **Yes**  | —              | Session signing key. Must be **at least 32 characters**. |
| `INKPOINTS_DB`     | No       | `inkpoints.db` | Path to the SQLite database file.                        |
| `INKPOINTS_ADDR`   | No       | `:8080`        | Address and port the server listens on.                  |

> ⚠️ **Never** commit `INKPOINTS_SECRET` to version control. Treat it like a password.

---

## 💻 Local Development

### Prerequisites

- [Go 1.23+](https://go.dev/dl/)
- [Git](https://git-scm.com/downloads)

---

### 🐧 macOS / Linux

```bash
# 1. Clone the repository
git clone https://github.com/AivarsSurva/TextExchangeApp.git
cd TextExchangeApp

# 2. Download Go dependencies
go mod download

# 3. Set required environment variables
export INKPOINTS_SECRET="a-random-string-of-at-least-32-characters!!"
# Optional overrides:
# export INKPOINTS_DB="inkpoints.db"
# export INKPOINTS_ADDR=":8080"

# 4. Run the app
go run ./cmd/server
```

---

### 🪟 Windows

You can use either **Command Prompt** or **PowerShell** — instructions for both are shown below.

```bash
# 1. Clone the repository
git clone https://github.com/AivarsSurva/TextExchangeApp.git
cd TextExchangeApp

# 2. Download Go dependencies
go mod download
```

**Command Prompt (`cmd.exe`):**

```cmd
:: 3. Set required environment variables
set INKPOINTS_SECRET=a-random-string-of-at-least-32-characters!!
:: Optional overrides:
:: set INKPOINTS_DB=inkpoints.db
:: set INKPOINTS_ADDR=:8080

:: 4. Run the app
go run ./cmd/server
```

**PowerShell:**

```powershell
# 3. Set required environment variables
$env:INKPOINTS_SECRET = "a-random-string-of-at-least-32-characters!!"
# Optional overrides:
# $env:INKPOINTS_DB   = "inkpoints.db"
# $env:INKPOINTS_ADDR = ":8080"

# 4. Run the app
go run ./cmd/server
```

> 💡 **Windows tip:** Environment variables set with `set` or `$env:` only last for the current terminal session. If you restart the terminal, you'll need to set them again. For convenience, you can create a `run.cmd` or `run.ps1` script with all the variables and the run command together.

---

Open your browser at **http://localhost:8080** 🎉

---

## 🚀 Deploying to Digital Ocean (512 MB Droplet)

Choose the guide that fits your needs:

- 🟡 [**Quick Deploy**](#-quick-deploy-minimum-setup) — App running in minutes, accessible via public IP. Good for testing or personal use.
- 🟢 [**Production Deploy**](#-production-deploy-proper-setup) — Nginx, HTTPS, systemd, firewall. The right way for a real audience.

---

## 🟡 Quick Deploy (Minimum Setup)

> ⏱️ ~10 minutes | No domain required | HTTP only (no SSL)
>
> The app will be accessible at `http://YOUR_SERVER_IP:8080`. This is enough to test it live on the internet, but **not recommended for real users** — traffic is unencrypted and the process won't survive a reboot.

### Step 1 — Create the Droplet

1. Log in to [Digital Ocean](https://cloud.digitalocean.com/)
2. Click **Create → Droplets**
3. Choose: **Ubuntu 24.04 LTS**, **Basic / Shared CPU**, **512 MB / 1 vCPU** ($4/mo)
4. Add your SSH key (or use a password — you'll need it to log in)
5. Click **Create Droplet** and copy the public IP shown on the dashboard

### Step 2 — SSH Into the Server

```bash
# Replace YOUR_SERVER_IP with the IP from the dashboard
ssh root@YOUR_SERVER_IP
```

### Step 3 — Install Go

```bash
# Update the package list so we get fresh software info
apt update

# Download Go (check https://go.dev/dl/ for the latest version)
wget https://go.dev/dl/go1.26.3.linux-amd64.tar.gz

# Extract Go into /usr/local — the standard install location on Linux
tar -C /usr/local -xzf go1.26.3.linux-amd64.tar.gz

# Tell the shell where to find the Go binary, and make it permanent
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.profile
source ~/.profile

# Confirm Go is installed correctly
go version
```

### Step 4 — Clone & Build the App

> ⚠️ **512 MB RAM issue:** Running `go build` directly on the server will fail with `signal: killed` — the Go compiler needs more RAM than the droplet has. The fix is to **create a temporary swap file** that gives the compiler extra virtual memory.

```bash
# 1. Create a 1 GB swap file — acts as overflow RAM stored on disk
sudo fallocate -l 1G /swapfile

# 2. Restrict access so only root can read/write it (required by Linux)
sudo chmod 600 /swapfile

# 3. Format the file as swap space
sudo mkswap /swapfile

# 4. Activate it — the kernel will now use it when RAM runs low
sudo swapon /swapfile

# 5. Verify — you should see ~1G in the "Swap" row
free -h
```

Now build normally:

```bash
# Download the source code from GitHub
git clone https://github.com/AivarsSurva/TextExchangeApp.git
cd TextExchangeApp

# Download Go library dependencies listed in go.mod
go mod download

# Compile everything into a single executable binary named "inkpoints"
go build -o inkpoints ./cmd/server
```

### Step 5 — Run the App

```bash
# INKPOINTS_SECRET: required — signs session cookies so they can't be faked.
# Must be at least 32 characters. Generate one with: openssl rand -base64 48
export INKPOINTS_SECRET="$(openssl rand -base64 48)"

# INKPOINTS_ADDR: the address and port to listen on.
# 0.0.0.0 means accept connections from anywhere (required for public access).
# Port 8080 is a common alternative to port 80 (which requires root).
export INKPOINTS_ADDR="0.0.0.0:8080"

# Start the app (runs in the foreground — close the terminal and it stops)
./inkpoints
```

✅ Open your browser at **`http://YOUR_SERVER_IP:8080`** — the app is live!

> 💡 To keep it running after you close the terminal, use `nohup ./inkpoints &`. But for anything more permanent, use the Production guide below.

---

## 🟢 Production Deploy (Proper Setup)

> ⏱️ ~30 minutes | Domain name required | HTTPS, systemd, Nginx, firewall
>
> This sets up the app properly: it survives reboots, restarts on crashes, runs behind a reverse proxy, and serves traffic over encrypted HTTPS. **This is the recommended setup.**

### Step 1 — Create the Droplet

1. Log in to [Digital Ocean](https://cloud.digitalocean.com/)
2. Click **Create → Droplets**
3. Choose: **Ubuntu 24.04 LTS**, **Basic / Shared CPU**, **512 MB / 1 vCPU**
4. Add your SSH key during setup (strongly recommended over password auth — if your key is on the server, no one can brute-force their way in)
5. Note the Droplet's public IP address

### Step 2 — Initial Server Setup

```bash
# Log into the server
ssh root@YOUR_SERVER_IP

# Apply all security patches and updates
apt update && apt upgrade -y

# Install git (to clone the repo) and ufw (the firewall tool)
apt install -y git ufw
```

#### 👤 Create a dedicated non-root user

Running the app as `root` is dangerous — a bug or exploit could have full system access. A dedicated user limits the blast radius.

```bash
# Create a new system user named "inkpoints"
adduser inkpoints

# Give them sudo access so they can run admin commands when needed
usermod -aG sudo inkpoints

# Copy your SSH public key to the new user so you can log in as them
rsync --archive --chown=inkpoints:inkpoints ~/.ssh /home/inkpoints

# Switch to the new user for all remaining steps
su - inkpoints
```

### Step 3 — Install Go

```bash
# Download the Go installer (check https://go.dev/dl/ for the latest version number)
wget https://go.dev/dl/go1.26.3.linux-amd64.tar.gz

# Extract Go to /usr/local — the conventional install location on Linux
sudo tar -C /usr/local -xzf go1.26.3.linux-amd64.tar.gz

# Add Go's bin directory to PATH so you can run "go" from anywhere.
# >> appends to ~/.profile so it persists across reboots and new login sessions.
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.profile
source ~/.profile  # apply the change to the current session without logging out

# Confirm everything worked
go version
```

### Step 4 — Build & Upload the Binary

> ⚠️ **512 MB RAM issue:** Running `go build` directly on the server will fail with `signal: killed` — the Go compiler needs more RAM than the droplet has. The fix is to **create a temporary swap file** that gives the compiler extra virtual memory.

```bash
# 1. Create a 1 GB swap file — acts as overflow RAM stored on disk
sudo fallocate -l 1G /swapfile

# 2. Restrict access so only root can read/write it (required by Linux)
sudo chmod 600 /swapfile

# 3. Format the file as swap space
sudo mkswap /swapfile

# 4. Activate it — the kernel will now use it when RAM runs low
sudo swapon /swapfile

# 5. Verify — you should see ~1G in the "Swap" row
free -h
```

Now clone and build:

```bash
# Clone the repo into a permanent home directory for this user
git clone https://github.com/AivarsSurva/TextExchangeApp.git /home/inkpoints/inkpoints
cd /home/inkpoints/inkpoints

# Download all Go library dependencies declared in go.mod
go mod download

# Compile to a single self-contained binary.
# All HTML templates are embedded inside the binary — no extra files needed at runtime.
go build -o inkpoints ./cmd/server
```

### Step 5 — Configure Environment Variables

Storing secrets in a file (not in shell history or the service unit) is best practice.

```bash
# Create a dedicated config directory for the app
sudo mkdir -p /etc/inkpoints

# Open the environment file in the nano text editor
sudo nano /etc/inkpoints/env
```

Paste the following — **replace the placeholder values**:

```ini
# The secret key used to sign and verify session cookies.
# Anyone with this value can forge sessions — keep it private.
# Generate a good one with: openssl rand -base64 48
INKPOINTS_SECRET=replace-this-with-a-long-random-string-of-32-or-more-chars

# Where to store the SQLite database file.
# Using /var/lib/ is the Linux convention for application data that must persist.
INKPOINTS_DB=/var/lib/inkpoints/inkpoints.db

# The address the Go server listens on internally.
# 127.0.0.1 means only accept connections from localhost (Nginx on the same machine).
# This prevents direct public access to the Go server — all traffic goes through Nginx.
INKPOINTS_ADDR=127.0.0.1:8080
```

Save and exit nano: press `Ctrl+X`, then `Y`, then `Enter`.

```bash
# Restrict the file so only root can read it — prevents other users from seeing your secret
sudo chmod 600 /etc/inkpoints/env

# Create the directory where the database file will live
sudo mkdir -p /var/lib/inkpoints

# Give the "inkpoints" user ownership so the app can write its database there
sudo chown inkpoints:inkpoints /var/lib/inkpoints
```

### Step 6 — Create a systemd Service

systemd is Linux's process manager. It will start the app on boot, restart it if it crashes, and manage its logs.

```bash
sudo nano /etc/systemd/system/inkpoints.service
```

Paste:

```ini
[Unit]
# Human-readable name shown in logs and systemctl output
Description=InkPoints web application

# Wait until the network is ready before starting — ensures the server can bind its port
After=network.target

[Service]
# Run as the unprivileged "inkpoints" user, not root
Type=simple
User=inkpoints

# The app's working directory — relative file paths (like the DB) are resolved from here
WorkingDirectory=/home/inkpoints/inkpoints

# Load environment variables from our secure file instead of hardcoding them here
EnvironmentFile=/etc/inkpoints/env

# The command that starts the app
ExecStart=/home/inkpoints/inkpoints/inkpoints

# Automatically restart the process if it exits with an error
Restart=on-failure

# Wait 5 seconds before restarting — prevents a crash loop from hammering the CPU
RestartSec=5

# --- Security hardening ---

# Prevent the process from gaining new privileges (e.g. via setuid binaries)
NoNewPrivileges=true

# Mount most of the filesystem as read-only for this process
ProtectSystem=strict

# Except for this path — the app must be able to write the SQLite database here
ReadWritePaths=/var/lib/inkpoints

[Install]
# Start this service when the system boots into normal (multi-user) mode
WantedBy=multi-user.target
```

```bash
# Tell systemd to pick up the new service file
sudo systemctl daemon-reload

# Enable the service so it starts automatically on every reboot
sudo systemctl enable inkpoints

# Start it right now (without needing a reboot)
sudo systemctl start inkpoints

# Check it started successfully — look for "Active: active (running)"
sudo systemctl status inkpoints
```

### Step 7 — Set Up Nginx as a Reverse Proxy

Nginx sits between the internet and the Go app. It handles HTTPS termination, passes real client IPs to the app, and can serve static files efficiently if needed.

```bash
sudo apt install -y nginx
```

```bash
# Create a new site config file for InkPoints
sudo nano /etc/nginx/sites-available/inkpoints
```

Paste (replace `yourdomain.com` with your actual domain):

```nginx
server {
    # Listen on port 80 (standard HTTP) — Certbot will add HTTPS (443) later
    listen 80;

    # The domain name(s) this block responds to
    server_name yourdomain.com www.yourdomain.com;

    location / {
        # Forward all requests to the Go app running locally on port 8080
        proxy_pass         http://127.0.0.1:8080;

        # Use HTTP/1.1 for the connection to the backend (required for keep-alive)
        proxy_http_version 1.1;

        # Pass the original Host header so the app knows which domain was requested
        proxy_set_header   Host              $host;

        # Pass the visitor's real IP — without this, the app would only see Nginx's IP
        proxy_set_header   X-Real-IP         $remote_addr;

        # Append to the chain of IPs if the request passed through multiple proxies
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;

        # Tell the app whether the original request was HTTP or HTTPS
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

```bash
# Activate the site by linking it into the enabled-sites directory
sudo ln -s /etc/nginx/sites-available/inkpoints /etc/nginx/sites-enabled/

# Test the config syntax before applying — always do this to catch typos
sudo nginx -t

# Apply the new config without dropping active connections
sudo systemctl reload nginx
```

### Step 8 — Enable HTTPS with Let's Encrypt 🔒

> ⚠️ **Prerequisite:** Your domain's DNS **A record** must point to the Droplet's IP *before* this step. DNS changes can take a few minutes to propagate — you can check with `nslookup yourdomain.com`.

```bash
# Install Certbot — the tool that gets and renews free SSL certificates
sudo apt install -y certbot python3-certbot-nginx

# Obtain a certificate and automatically update the Nginx config to use it.
# Certbot will also set up an automatic redirect from HTTP → HTTPS.
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Certbot sets up a background timer to auto-renew the certificate before it expires. Verify it's active:

```bash
sudo systemctl status certbot.timer
```

### Step 9 — Configure the Firewall 🛡️

UFW (Uncomplicated Firewall) blocks all ports except the ones we explicitly allow.

```bash
# Allow SSH (port 22) — do this FIRST or you'll lock yourself out
sudo ufw allow OpenSSH

# Allow HTTP (80) and HTTPS (443) — the "Nginx Full" profile covers both
sudo ufw allow 'Nginx Full'

# Enable the firewall — all other ports are now blocked
sudo ufw enable

# Verify the rules look correct
sudo ufw status
```

> ✅ Before closing your SSH session, open a **new terminal tab** and confirm you can still SSH in. Better safe than locked out!

---

## 🔄 Deploying Updates

Each time you push a new version, SSH in and run:

```bash
cd /home/inkpoints/inkpoints

# Pull the latest changes from GitHub
git pull

# Recompile the binary with the new code
go build -o inkpoints ./cmd/server

# Restart the service — systemd will swap in the new binary with zero manual effort
sudo systemctl restart inkpoints
```

---

## 📊 Memory & Performance Notes

| Component               | Approx. footprint                          |
|-------------------------|--------------------------------------------|
| Go binary (idle)        | ~15–25 MB RSS                              |
| SQLite (WAL mode)       | Minimal; page cache managed by the OS      |
| Nginx                   | ~5 MB                                      |
| **Total (comfortable)** | **< 80 MB** — well within the 512 MB limit |

SQLite is configured with **WAL mode** (Write-Ahead Logging), which allows concurrent reads while a write is in progress — perfect for a single-server setup with modest traffic.

---

## 🔐 Security Checklist

Before going live, make sure you've ticked all of these:

- [ ] `INKPOINTS_SECRET` is a random 32+ character string, unique to this deployment
- [ ] `/etc/inkpoints/env` has permissions `600` (only root can read it)
- [ ] UFW firewall is enabled; only ports 22, 80, and 443 are open
- [ ] HTTPS is enabled and working via Let's Encrypt
- [ ] The app runs as a non-root user (`inkpoints`)
- [ ] SSH password authentication is disabled (key-only login)

**To disable SSH password login** (highly recommended if you have an SSH key set up):

```bash
sudo nano /etc/ssh/sshd_config
# Find the line and change it to:  PasswordAuthentication no
sudo systemctl reload sshd
```

---

## 📁 Project Structure

```
TextExchangeApp/
├── cmd/
│   └── server/
│       └── main.go          # Entry point — reads env vars, wires up routes
├── internal/
│   ├── db/
│   │   ├── db.go            # Opens SQLite, runs schema migrations on startup
│   │   └── schema.sql       # Table definitions (users, texts, purchases)
│   ├── handlers/
│   │   └── handlers.go      # HTTP handlers for auth, explore, craft, sell, my-texts
│   └── session/             # Cookie-based session signing and verification
├── web/
│   ├── templates/           # Go html/template files (embedded into the binary)
│   └── web.go               # embed.FS declaration for templates
├── go.mod                   # Go module definition and dependency versions
└── go.sum                   # Checksums for dependency integrity verification
```

---

## 📄 License

MIT — see [LICENSE](LICENSE) for details.
