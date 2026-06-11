# How to SSH Generate Public Key: The Complete Guide for Linux, Mac & Windows

You're staring at a terminal, about to connect to your VPS for the first time. Someone told you to "just use SSH keys" like it's the most obvious thing in the world. Meanwhile, you're sitting there wondering what a public key even is and why your password suddenly isn't good enough.

No judgment here. SSH key authentication is one of those things that sounds intimidating until someone actually walks you through it — and then it clicks instantly. Let's do that right now.

---

## What Is an SSH Key and Why Bother?

Think of SSH keys like a padlock and key system. You put the padlock (public key) on the server. You keep the key (private key) on your machine. When you connect, the server checks if your key opens its padlock — no password needed.

The practical benefits:

- **No brute-force risk** — automated password-guessing bots can't touch you
- **No typing passwords** — connect in one command, every time
- **Works everywhere** — Linux, Mac, Windows, cloud servers, VPS providers
- **Required by most serious hosting** — especially premium VPS providers like DMIT that optimize for security-conscious users

Once you go SSH keys, you won't go back.

---

## Understanding Key Types Before You Generate

When you run the key generation command, you'll pick an algorithm. Here's what actually matters:

| Algorithm | Security Level | Speed | Recommended Use |
|-----------|---------------|-------|-----------------|
| **Ed25519** | Very High | Fast | Best choice for new setups |
| **RSA 4096** | High | Moderate | Wide compatibility, legacy support |
| **ECDSA** | High | Fast | Good alternative to Ed25519 |
| **DSA** | Deprecated | — | Do not use |

**Short answer**: Use Ed25519 unless you have a specific reason to use RSA. Ed25519 is smaller, faster, and just as secure.

---

## How to SSH Generate Public Key on Linux and macOS

This is the easiest scenario. Both systems ship with OpenSSH pre-installed.

### Step 1: Open Your Terminal

On Linux, press `Ctrl + Alt + T` or search for "Terminal" in your applications. On macOS, find it in Applications → Utilities → Terminal, or just Spotlight search "Terminal."

### Step 2: Run the Key Generation Command

For Ed25519 (recommended):

bash
ssh-keygen -t ed25519 -C "your_email@example.com"


For RSA 4096 (if you need broader compatibility):

bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"


The `-C` flag adds a comment — typically your email — so you can identify the key later. It doesn't affect security.

### Step 3: Choose Where to Save the Key

You'll see this prompt:


Enter file in which to save the key (/home/username/.ssh/id_ed25519):


Just hit **Enter** to accept the default location. The default (`~/.ssh/`) is where all SSH tools expect to find your keys automatically.

### Step 4: Set a Passphrase (Optional but Smart)


Enter passphrase (empty for no passphrase):


A passphrase encrypts your private key on disk. If someone gets your computer, they still can't use your key without the passphrase. For servers you access frequently, you can skip this and use `ssh-agent` to handle it (more on that below).

### Step 5: Your Keys Are Generated

You'll see something like:


Your identification has been saved in /home/username/.ssh/id_ed25519
Your public key has been saved in /home/username/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx your_email@example.com


Two files were created:
- `id_ed25519` — your **private key** (never share this)
- `id_ed25519.pub` — your **public key** (this goes on servers)

### Step 6: View Your Public Key

bash
cat ~/.ssh/id_ed25519.pub


You'll see a single long line starting with `ssh-ed25519`. That's what you'll copy to your server.

---

## How to SSH Generate Public Key on Windows

Windows has two good options. Pick the one that fits your setup.

### Option A: Windows PowerShell / Command Prompt (Windows 10/11)

Windows 10 version 1809 and later include OpenSSH. Open PowerShell as Administrator and check:

powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'


If it shows `NotPresent`, install it:

powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0


Then generate your key exactly as on Linux:

powershell
ssh-keygen -t ed25519 -C "your_email@example.com"


Your keys will be saved to `C:\Users\YourUsername\.ssh\`.

### Option B: PuTTYgen (Classic Windows SSH Tool)

1. Download PuTTY from the official site (includes PuTTYgen)
2. Open **PuTTYgen**
3. Select **EdDSA** or **RSA** with 4096 bits
4. Click **Generate** and move your mouse around to create randomness
5. Add a passphrase in the Key passphrase fields
6. Click **Save private key** (`.ppk` format for PuTTY use)
7. Copy the public key text from the box at the top — that's what goes on your server

> **Note for Windows users**: If you're switching from PuTTY to OpenSSH-based tools, you can convert `.ppk` keys using PuTTYgen's Conversions menu. Or just generate fresh Ed25519 keys with the PowerShell method and start clean.

---

## Adding Your Public Key to a Server

Generating the key is only half the job. You need to get the public key onto your server.

### Method 1: ssh-copy-id (Easiest — Linux/Mac)

bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub username@your-server-ip


This handles everything automatically. You'll type your password once, and after that — never again.

### Method 2: Manual Copy (Works Everywhere)

1. Display your public key:
bash
cat ~/.ssh/id_ed25519.pub


2. Copy the entire output (starts with `ssh-ed25519`, ends with your comment)

3. SSH into your server with your password:
bash
ssh username@your-server-ip


4. Create the `.ssh` directory if it doesn't exist:
bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh


5. Add your public key:
bash
echo "paste-your-public-key-here" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys


### Method 3: Control Panel (VPS Providers)

Most VPS providers let you add SSH keys directly in the dashboard before provisioning a server. You paste your public key once, and every new server you spin up automatically gets it configured. This is the cleanest workflow — no password login needed at all.

👉 [Get a DMIT VPS with SSH Key Authentication](https://www.dmit.io/aff.php?aff=18446)

---

## Using ssh-agent to Manage Your Keys

If you set a passphrase on your key (good idea), typing it every connection gets old fast. `ssh-agent` holds your decrypted key in memory during your session.

bash
# Start the agent
eval "$(ssh-agent -s)"

# Add your key (enter passphrase once)
ssh-add ~/.ssh/id_ed25519


On macOS, add this to your `~/.ssh/config` file to persist across reboots:


Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519


On Linux, most desktop environments start `ssh-agent` automatically. If not, add the `eval` line to your `~/.bashrc` or `~/.zshrc`.

---

## Managing Multiple SSH Keys

Running multiple servers — maybe a personal VPS, a work server, and a GitHub account? Create separate keys and use `~/.ssh/config` to route them automatically.

bash
# Generate a second key with a distinct name
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_work -C "work@company.com"


Then configure `~/.ssh/config`:


# Personal VPS
Host my-vps
  HostName 123.45.67.89
  User root
  IdentityFile ~/.ssh/id_ed25519

# Work server
Host work-server
  HostName work.example.com
  User deploy
  IdentityFile ~/.ssh/id_ed25519_work

# GitHub
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github


Now `ssh my-vps` connects instantly with the right key. No flags, no confusion.

---

## Troubleshooting Common SSH Key Issues

**"Permission denied (publickey)"**

The most common error. Check in this order:
1. Is the public key actually in `~/.ssh/authorized_keys` on the server?
2. Are file permissions correct? (`chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`)
3. Is the SSH daemon configured to allow key auth? Check `/etc/ssh/sshd_config` for `PubkeyAuthentication yes`
4. Are you using the right private key? Try `ssh -i ~/.ssh/id_ed25519 user@server` explicitly

**"WARNING: UNPROTECTED PRIVATE KEY FILE!"**

Your private key permissions are too open. Fix it:
bash
chmod 600 ~/.ssh/id_ed25519


**"Connection refused"**

The SSH service might not be running, or it's on a non-standard port. Try:
bash
ssh -p 2222 user@server  # if SSH runs on port 2222


**Key not being used automatically**

Make sure your key is named with a standard name (`id_ed25519`, `id_rsa`) or explicitly reference it in `~/.ssh/config`.

---

## Why Your Choice of VPS Provider Matters for SSH Security

Here's something that gets overlooked: SSH key security only protects you at the authentication layer. The underlying server infrastructure matters too. A VPS running on flaky hardware, oversold nodes, or poor network routing undermines the security story even if your keys are perfect.

This is where DMIT stands out. If you're deploying servers that you'll actually connect to over SSH — whether for development, personal projects, or production workloads — the network quality and reliability of your hosting provider is part of your security posture.

DMIT operates premium VPS infrastructure across Los Angeles, Hong Kong, Tokyo, and San Jose, with network tiers optimized for different use cases:

- **Premium (CN2 GIA)**: Ultra-low latency routing, especially for Asia-Pacific connections
- **Eyeball (CMIN2)**: High-performance routing optimized for end-user traffic patterns
- **Tier 1**: Standard international routing, excellent price-to-performance ratio

👉 [Explore DMIT VPS Plans](https://www.dmit.io/aff.php?aff=18446)

---

## DMIT VPS Plans: Full Comparison

### Los Angeles — Tier 1 Network (Best Value Entry Point)

| Plan | CPU | RAM | Storage | Bandwidth | Price | Purchase |
|------|-----|-----|---------|-----------|-------|---------|
| TINY | 1 vCPU | 2GB | 20GB SSD | 1TB @ 1Gbps | $6.90/mo | 👉 [Order TINY](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-tiny) |
| STARTER | 2 vCPU | 2GB | 80GB SSD | 3TB @ 10Gbps | $12.90/mo | 👉 [Order STARTER](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-starter) |
| MINI | 4 vCPU | 4GB | 80GB SSD | 5TB @ 10Gbps | $21.90/mo | 👉 [Order MINI](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-mini) |
| MICRO | 4 vCPU | 4GB | 160GB SSD | 7TB @ 10Gbps | $32.90/mo | 👉 [Order MICRO](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-micro) |
| MEDIUM | 6 vCPU | 8GB | 160GB SSD | 15TB @ 10Gbps | $49.90/mo | 👉 [Order MEDIUM](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-medium) |
| LARGE | 8 vCPU | 16GB | 320GB SSD | 25TB @ 10Gbps | $99.90/mo | 👉 [Order LARGE](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-large) |
| GIANT | 12 vCPU | 24GB | 640GB SSD | 50TB @ 10Gbps | $199.90/mo | 👉 [Order GIANT](https://www.dmit.io/aff.php?aff=18446&pid=lax-t1-giant) |

### Los Angeles — Premium Network (CN2 GIA, Best for Asia Routing)

| Plan | CPU | RAM | Storage | Bandwidth | Price | Purchase |
|------|-----|-----|---------|-----------|-------|---------|
| TINY | 1 vCPU | 2GB | 20GB SSD | 1TB @ 1Gbps | $37.99/quarter | 👉 [Order TINY](https://www.dmit.io/aff.php?aff=18446&pid=lax-pro-tiny) |
| STARTER | 2 vCPU | 2GB | 80GB SSD | 3TB @ 10Gbps | $38.90/mo | 👉 [Order STARTER](https://www.dmit.io/aff.php?aff=18446&pid=lax-pro-starter) |
| MINI | 4 vCPU | 4GB | 80GB SSD | 5TB @ 10Gbps | $76.90/mo | 👉 [Order MINI](https://www.dmit.io/aff.php?aff=18446&pid=lax-pro-mini) |
| MICRO | 4 vCPU | 4GB | 160GB SSD | 7TB @ 10Gbps | $99.90/mo | 👉 [Order MICRO](https://www.dmit.io/aff.php?aff=18446&pid=lax-pro-micro) |
| MEDIUM | 6 vCPU | 8GB | 160GB SSD | 15TB @ 10Gbps | $219.90/mo | 👉 [Order MEDIUM](https://www.dmit.io/aff.php?aff=18446&pid=lax-pro-medium) |
| GIANT | 12 vCPU | 24GB | 640GB SSD | 50TB @ 10Gbps | $839.90/mo | 👉 [Order GIANT](https://www.dmit.io/aff.php?aff=18446&pid=lax-pro-giant) |

### Hong Kong — Premium Network (CN2 GIA + AS9929 + CMI)

| Plan | CPU | RAM | Storage | Bandwidth | Price | Purchase |
|------|-----|-----|---------|-----------|-------|---------|
| TINY | 1 vCPU | 2GB | 20GB SSD | 1TB | $39.90/mo | 👉 [Order TINY](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-tiny) |
| STARTER | 2 vCPU | 2GB | 80GB SSD | 3TB | $79.90/mo | 👉 [Order STARTER](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-starter) |
| MINI | 4 vCPU | 4GB | 80GB SSD | 5TB | $119.90/mo | 👉 [Order MINI](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-mini) |
| MICRO | 4 vCPU | 4GB | 160GB SSD | 7TB | $159.90/mo | 👉 [Order MICRO](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-micro) |
| MEDIUM | 6 vCPU | 8GB | 160GB SSD | 15TB | $179.90/mo | 👉 [Order MEDIUM](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-medium) |
| LARGE | 8 vCPU | 16GB | 320GB SSD | 25TB | $239.90/mo | 👉 [Order LARGE](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-large) |
| GIANT | 12 vCPU | 24GB | 640GB SSD | 50TB | $499.90/mo | 👉 [Order GIANT](https://www.dmit.io/aff.php?aff=18446&pid=hkg-pro-giant) |

### Hong Kong — Eyeball Network

| Plan | CPU | RAM | Storage | Bandwidth | Price | Purchase |
|------|-----|-----|---------|-----------|-------|---------|
| TINYv2 | 1 vCPU | 2GB | 20GB SSD | 1TB | $29.90/mo | 👉 [Order TINYv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-tinyv2) |
| STARTERv2 | 2 vCPU | 2GB | 80GB SSD | 3TB | $59.90/mo | 👉 [Order STARTERv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-starterv2) |
| MINIv2 | 4 vCPU | 4GB | 80GB SSD | 5TB | $89.90/mo | 👉 [Order MINIv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-miniv2) |
| MICROv2 | 4 vCPU | 4GB | 160GB SSD | 7TB | $129.90/mo | 👉 [Order MICROv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-microv2) |
| MEDIUMv2 | 6 vCPU | 8GB | 160GB SSD | 15TB | $199.90/mo | 👉 [Order MEDIUMv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-mediumv2) |
| LARGEv2 | 8 vCPU | 16GB | 320GB SSD | 25TB | $389.90/mo | 👉 [Order LARGEv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-largev2) |
| GIANTv2 | 12 vCPU | 24GB | 640GB SSD | 50TB | $789.90/mo | 👉 [Order GIANTv2](https://www.dmit.io/aff.php?aff=18446&pid=hkg-eb-giantv2) |

### Tokyo — Premium Network

| Plan | CPU | RAM | Storage | Bandwidth | Price | Purchase |
|------|-----|-----|---------|-----------|-------|---------|
| TINY | 1 vCPU | 2GB | 20GB SSD | 1TB | $21.90/mo | 👉 [Order TINY](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-tiny) |
| STARTER | 2 vCPU | 2GB | 80GB SSD | 3TB | $39.90/mo | 👉 [Order STARTER](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-starter) |
| MINI | 4 vCPU | 4GB | 80GB SSD | 5TB | $79.90/mo | 👉 [Order MINI](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-mini) |
| MICRO | 4 vCPU | 4GB | 160GB SSD | 7TB | $159.90/mo | 👉 [Order MICRO](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-micro) |
| MEDIUM | 6 vCPU | 8GB | 160GB SSD | 15TB | $259.90/mo | 👉 [Order MEDIUM](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-medium) |
| LARGE | 8 vCPU | 16GB | 320GB SSD | 25TB | $429.90/mo | 👉 [Order LARGE](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-large) |
| GIANT | 12 vCPU | 24GB | 640GB SSD | 50TB | $799.90/mo | 👉 [Order GIANT](https://www.dmit.io/aff.php?aff=18446&pid=tyo-pro-giant) |

### Tokyo — Eyeball Network

| Plan | CPU | RAM | Storage | Bandwidth | Price | Purchase |
|------|-----|-----|---------|-----------|-------|---------|
| TINY | 1 vCPU | 2GB | 20GB SSD | 1TB | $25.90/mo | 👉 [Order TINY](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-tiny) |
| STARTER | 2 vCPU | 2GB | 80GB SSD | 3TB | $55.90/mo | 👉 [Order STARTER](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-starter) |
| MINI | 4 vCPU | 4GB | 80GB SSD | 5TB | $85.90/mo | 👉 [Order MINI](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-mini) |
| MICRO | 4 vCPU | 4GB | 160GB SSD | 7TB | $119.90/mo | 👉 [Order MICRO](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-micro) |
| MEDIUM | 6 vCPU | 8GB | 160GB SSD | 15TB | $179.90/mo | 👉 [Order MEDIUM](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-medium) |
| LARGE | 8 vCPU | 16GB | 320GB SSD | 25TB | $369.90/mo | 👉 [Order LARGE](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-large) |
| GIANT | 12 vCPU | 24GB | 640GB SSD | 50TB | $749.90/mo | 👉 [Order GIANT](https://www.dmit.io/aff.php?aff=18446&pid=tyo-eb-giant) |

---

## Current DMIT Promo Codes

If you're buying a DMIT plan, these active discount codes are worth applying at checkout:

| Code | Discount | Applies To | Billing |
|------|----------|-----------|---------|
| `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` | 20% off recurring | LA Eyeball | Quarterly/Annual |
| `2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF` | 30% off recurring | Tokyo Tier 1 | Quarterly/Annual |
| `HKG-T1-ANNUALLY-45OFF-RECUR` | 45% off + spec upgrade | HK Tier 1 | Annual only |

The Hong Kong annual code is particularly strong — 45% off plus upgraded specs means you're getting significantly more hardware than the base plan shows.

👉 [Apply Discount and Order DMIT VPS](https://www.dmit.io/aff.php?aff=18446)

---

## SSH Key Best Practices Checklist

Before you call your setup done, run through this:

- [ ] Generated Ed25519 key (not DSA, not RSA 2048)
- [ ] Set a passphrase on the private key
- [ ] Private key permissions are `600`
- [ ] `.ssh` directory permissions are `700`
- [ ] `authorized_keys` file permissions are `600`
- [ ] Tested key login works before disabling password auth
- [ ] Disabled password authentication in `/etc/ssh/sshd_config` (`PasswordAuthentication no`)
- [ ] Backed up private key securely (encrypted external drive or password manager)
- [ ] Using ssh-agent or SSH config to manage multiple keys

That last item — disabling password auth after confirming key login works — is the one most people skip. Don't skip it. It closes off the entire brute-force attack surface instantly.

---

## Disabling Password Authentication (Do This After Key Login Confirms Working)

Only do this once you've verified key-based login works:

bash
sudo nano /etc/ssh/sshd_config


Find and set:


PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys


Restart SSH:

bash
sudo systemctl restart sshd


From this point forward, only someone with your private key can log in. Password brute-force attacks are simply irrelevant.

---

## Wrapping Up

SSH key generation takes about two minutes. The security improvement over passwords is not incremental — it's categorical. Once your keys are set up and password auth is disabled, an entire class of attacks against your server just stops being possible.

The workflow is always the same:
1. Generate keys locally (`ssh-keygen`)
2. Copy public key to server (`ssh-copy-id` or manually)
3. Verify key login works
4. Disable password auth

That's it. You're done.

If you're spinning up a new server and want reliable infrastructure to SSH into — whether for development, personal hosting, or production — DMIT's network quality and location options make it worth a look. The Tier 1 plans start at reasonable prices, and the premium CN2 GIA routing is genuinely excellent for Asia-Pacific latency.

👉 [Get Started with DMIT VPS](https://www.dmit.io/aff.php?aff=18446)
