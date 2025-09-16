# 📦 Installation Guide

Get VaultAI up and running in your Obsidian vault. Choose between the easy Community Plugin installation or manual setup for advanced users.

## 🎯 Prerequisites

Before installing VaultAI, ensure you have:

### Obsidian Requirements
- **Obsidian v0.15.0 or higher** - Check your version in Settings → About
- **Community Plugins enabled** - Required for plugin installation

### API Key Setup
You'll need a **Google Gemini API key** (free tier available):

1. **Visit** [Google AI Studio](https://makersuite.google.com/app/apikey)
2. **Sign in** with your Google account
3. **Click** "Create API Key"
4. **Copy** the key - you'll need it after installation

> 💡 **Free Tier**: Google Gemini offers generous free usage limits perfect for most users!

## 🚀 Method 1: Community Plugins (Recommended)

The easiest way to install VaultAI - everything happens within Obsidian.

### Step 1: Enable Community Plugins
1. Open **Obsidian Settings** (`Ctrl/Cmd + ,`)
2. Navigate to **Community Plugins**
3. If you see "Safe mode is enabled", click **Turn off Safe Mode**
4. Click **Browse** to open the plugin browser

### Step 2: Find VaultAI
1. **Search** for "VaultAI" in the plugin browser
2. **Look** for the plugin by "0xneobyte"
3. **Click** on the VaultAI plugin

### Step 3: Install & Enable
1. **Click** "Install" - download happens automatically
2. **Click** "Enable" after installation completes
3. **Success!** VaultAI is now active in your vault

### Step 4: Configure Your API Key
1. In **Settings**, find **VaultAI** under Community Plugins
2. **Paste** your Gemini API key in the "API Key" field
3. **Click** "Save" - you're ready to go!

## 🛠️ Method 2: Manual Installation

For advanced users who prefer manual installation or need beta versions.

### Step 1: Download Release Files
1. **Visit** [VaultAI Releases](https://github.com/0xneobyte/VaultAI/releases)
2. **Download** the latest release zip file
3. **Extract** the contents to get these files:
   - `main.js`
   - `manifest.json` 
   - `styles.css`

### Step 2: Install to Your Vault
1. **Navigate** to your vault folder
2. **Open** the `.obsidian/plugins/` directory
3. **Create** a new folder named `vaultai`
4. **Copy** the three files into the `vaultai` folder

Your structure should look like:
```
.obsidian/
└── plugins/
    └── vaultai/
        ├── main.js
        ├── manifest.json
        └── styles.css
```

### Step 3: Enable the Plugin
1. **Restart** Obsidian or reload with `Ctrl/Cmd+R`
2. **Go to** Settings → Community Plugins
3. **Find** VaultAI in the list
4. **Toggle** it on to enable

### Step 4: Add Your API Key
1. **Configure** the plugin in Settings → VaultAI
2. **Enter** your Gemini API key
3. **Save** and start using VaultAI!

## 🔧 Verification & Testing

After installation, verify everything works:

### Quick Test
1. **Look** for the 🤖 icon in the bottom-right corner
2. **Click** it to open the chat interface
3. **Try** a simple command like "Hello, VaultAI!"
4. **Expect** a response confirming the plugin is working

### Feature Check
Test these key features to ensure full functionality:

- **💬 Basic Chat**: Ask a simple question
- **📍 Insert Mode**: Enable and test cursor insertion  
- **⌨️ Keyboard Shortcut**: Try `Ctrl/Cmd+Shift+V`
- **🎨 Command Palette**: Search for VaultAI commands

## ❗ Troubleshooting Installation

### Common Issues & Solutions

**"Plugin not appearing in Community Plugins"**
- Ensure you're running Obsidian v0.15.0+
- Check that Safe Mode is disabled
- Restart Obsidian and try again

**"API key not working"**
- Verify your Gemini API key is correct
- Check if you have remaining quota in Google AI Studio
- Ensure no extra spaces in the API key field

**"Chat interface not opening"**
- Look for the 🤖 icon in bottom-right corner
- Try the keyboard shortcut `Ctrl/Cmd+Shift+V`
- Check if the plugin is enabled in Settings

**"Manual installation not working"**
- Verify file structure matches exactly as shown
- Check file permissions on your vault folder
- Restart Obsidian after copying files

### Getting Help
Still having issues? Get support:

- **🐛 Report bugs** on [GitHub Issues](https://github.com/0xneobyte/VaultAI/issues)
- **💬 Ask questions** in [GitHub Discussions](https://github.com/0xneobyte/VaultAI/discussions)
- **📚 Check** our [Troubleshooting Guide](Troubleshooting)

## 🎉 Next Steps

Successfully installed? Here's what to explore next:

1. **[🚀 Getting Started](Getting-Started)** - Configure settings and first use
2. **[📍 Deep Editor Integration](Deep-Editor-Integration)** - Master cursor-aware AI
3. **[✨ Custom Prompts](Custom-Prompts-Guide)** - Create reusable AI commands
4. **[⌨️ Keyboard Shortcuts](Keyboard-Shortcuts)** - Speed up your workflow

---

> 🎯 **Pro Tip**: After installation, spend a few minutes exploring the settings to customize VaultAI for your workflow!