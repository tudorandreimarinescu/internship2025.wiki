# 🔐 Setting Up SSH Keys for GitHub Access (Windows & macOS)

If you've been granted push access to this repository, you’ll need to authenticate using **SSH keys**. This guide will walk you through generating and configuring SSH keys on **Windows** and **macOS**.

---

## ✅ Prerequisites
- A [GitHub account](https://github.com/)
- [Git](https://git-scm.com/) installed:
  - macOS: Pre-installed
  - Windows: Install from the [Git website](https://git-scm.com/)

---

## 🪟 Windows Setup

### 1. Open Git Bash and Check for Existing SSH Keys
```sh
ls ~/.ssh
```
If you see `id_rsa` and `id_rsa.pub`, skip to step 3.

---

### 2. Generate a New SSH Key
```sh
ssh-keygen -t ed25519 -C "your_email@example.com"
```
- Press **Enter** to accept the default save location.
- Optionally enter a passphrase (or press Enter to skip).

---

### 3. Start the SSH Agent and Add Your Key
```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

---

### 4. Copy the Public Key
```sh
cat ~/.ssh/id_ed25519.pub
```
Copy the output to your clipboard.

---

### 5. Add the SSH Key to GitHub
1. Go to **GitHub → Settings → SSH and GPG keys**
2. Click **New SSH key**
3. Name it (e.g., `Windows Laptop`) and paste the key

---

### 6. Set Your Remote URL to Use SSH
```sh
git remote set-url origin git@github.com:your-username/your-repo.git
git remote -v  # to confirm
```

---

## 🍏 macOS Setup

### 1. Open Terminal and Check for Existing SSH Keys
```sh
ls ~/.ssh
```
If `id_ed25519` and `id_ed25519.pub` exist, skip to step 3.

---

### 2. Generate a New SSH Key
```sh
ssh-keygen -t ed25519 -C "your_email@example.com"
```
- Press **Enter** to accept the default save location.
- Optionally add a passphrase.

---

### 3. Start the SSH Agent and Add the Key
```sh
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

---

### 4. Copy the Public Key
```sh
pbcopy < ~/.ssh/id_ed25519.pub
```
This copies the key to your clipboard.

---

### 5. Add the SSH Key to GitHub
1. Go to **GitHub → Settings → SSH and GPG keys**
2. Click **New SSH key**
3. Name it (e.g., `MacBook Pro`) and paste the key

---

### 6. Set Your Remote URL to Use SSH
```sh
git remote set-url origin git@github.com:your-username/your-repo.git
git remote -v  # to confirm
```

---

## 🧪 Final Test (Both Platforms)

### Test your connection:
```sh
ssh -T git@github.com
```
You should see:
```
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

### Push to the repository:
```sh
git push origin main
```
*(or your working branch)*
