# ✅ Mac Dev Box Setup Checklist

Run these commands line-by-line on a fresh macOS dev machine.

---

## Finder Settings

```bash
chflags nohidden ~/Library
defaults write com.apple.finder AppleShowAllFiles YES
defaults write com.apple.finder ShowStatusBar -bool true
killall Finder
```

---

## Homebrew & Xcode

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## Essential Applications

```bash
brew install --cask visual-studio-code
brew install --cask powershell
brew install --cask iterm2
brew install --cask docker
```

---

## Python

```bash
brew install pyenv
echo 'eval "$(pyenv init --path)"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
brew install poetry
```

---

## Terraform

```bash
brew install terraform
terraform -install-autocomplete
```

---

## Postman

```bash
brew install --cask postman
```

---

## AWS CLI

```bash
brew install awscli
```

---

## Git & GitLab

```bash
brew install git
ssh-keygen -t ed25519 -C "your.email@example.com"
cat ~/.ssh/id_ed25519.pub
```

➡️ Copy the output and paste into GitLab:  
`User Settings → SSH Keys → Add new key`

---

## Shell & Prompt (choose one)

### Option A — Oh My Zsh + Powerlevel10k

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
brew install powerlevel10k
brew install --cask font-meslo-lg-nerd-font
```

Then set **MesloLGS NF** as font in Terminal/iTerm2.  
Run `p10k configure` to set up the prompt.

### Option B — Oh My Posh

```bash
brew install jandedobbeleer/oh-my-posh/oh-my-posh
mkdir -p ~/.poshthemes
curl -fsSL https://ohmyposh.dev/themes | tar -xz -C ~/.poshthemes
chmod u+rw ~/.poshthemes/*.omp.*
echo 'eval "$(oh-my-posh init zsh --config ~/.poshthemes/atomic.omp.json)"' >> ~/.zshrc
```

---

## Recommended Extras

```bash
brew install zsh-autosuggestions zsh-syntax-highlighting

# Add to end of ~/.zshrc:
source /opt/homebrew/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /opt/homebrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh

# If error: add to ~/.zshenv
export ZSH_HIGHLIGHT_HIGHLIGHTERS_DIR=/opt/homebrew/share/zsh-syntax-highlighting/highlighters

brew install fzf jq htop
brew install gh
brew install nvm
```
