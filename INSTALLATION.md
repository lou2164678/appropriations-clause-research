# Installation Guide (Technical Setup)

**Audience**: IT/DevOps personnel or technical users setting up this system for a researcher

**Time Required**: 30-45 minutes

---

## 📋 Prerequisites Checklist

Before starting, ensure you have:

- [ ] **Operating System**: macOS 10.15+, Windows 10+, or Linux
- [ ] **Administrator access** to install software
- [ ] **Internet connection** for downloads
- [ ] **Claude Desktop account** (free at anthropic.com)
- [ ] **Node.js 18+** and **npm** installed
- [ ] **Git** installed

---

## 🔧 Installation Steps

### Step 1: Install Required Software

#### 1.1 Install Node.js (if not already installed)

**macOS (using Homebrew)**:
```bash
brew install node
```

**Windows**:
- Download from: https://nodejs.org/
- Run installer, choose LTS version
- Verify: `node --version` (should show v18 or higher)

**Linux (Ubuntu/Debian)**:
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Verify installation**:
```bash
node --version  # Should show v18.x.x or higher
npm --version   # Should show 9.x.x or higher
```

---

#### 1.2 Install Claude Desktop

**Download**:
- Visit: https://claude.ai/download
- Choose your operating system
- Install the application

**macOS**: Drag to Applications folder  
**Windows**: Run installer  
**Linux**: Follow AppImage or Snap instructions

**Verify installation**:
- Open Claude Desktop app
- Sign in with Anthropic account (create free account if needed)
- Confirm chat interface loads

---

#### 1.3 Install mem-agent MCP Server

**Via npx (recommended - no global install)**:
```bash
# Test that npx can access mem-agent
npx -y @driaforall/mem-agent --version
```

**Alternative: Global install**:
```bash
npm install -g @driaforall/mem-agent
```

**Verify**:
```bash
# If globally installed
mem-agent --version

# If using npx
npx @driaforall/mem-agent --version
```

---

### Step 2: Clone/Download This Repository

**Option A: Clone with Git**:
```bash
cd ~/Desktop  # Or wherever you want it
git clone https://github.com/[your-repo]/appropriations-clause-research.git
cd appropriations-clause-research
```

**Option B: Download ZIP**:
1. Download ZIP from repository
2. Extract to desired location (e.g., Desktop)
3. Open terminal in extracted folder

**Verify directory structure**:
```bash
ls -la
# Should see: README.md, memory/, START-HERE.md, etc.
```

---

### Step 3: Configure Claude Desktop for MCP

#### 3.1 Locate Claude Desktop Config File

**macOS**:
```bash
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows**:
```
%APPDATA%\Claude\claude_desktop_config.json
```

**Linux**:
```bash
~/.config/Claude/claude_desktop_config.json
```

---

#### 3.2 Edit Configuration File

**Create/edit the config file**:

**macOS/Linux**:
```bash
# Open in default editor
open ~/Library/Application\ Support/Claude/claude_desktop_config.json

# Or use nano
nano ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Windows**:
```powershell
notepad %APPDATA%\Claude\claude_desktop_config.json
```

---

#### 3.3 Add mem-agent MCP Server Configuration

**Copy this configuration** (replace `/FULL/PATH/TO/` with actual path):

```json
{
  "mcpServers": {
    "mem-agent": {
      "command": "npx",
      "args": [
        "-y",
        "@driaforall/mem-agent"
      ],
      "env": {
        "MEMORY_PATH": "/FULL/PATH/TO/appropriations-clause-research/memory"
      }
    }
  }
}
```

**Example with actual path (macOS)**:
```json
{
  "mcpServers": {
    "mem-agent": {
      "command": "npx",
      "args": [
        "-y",
        "@driaforall/mem-agent"
      ],
      "env": {
        "MEMORY_PATH": "/Users/louissergiacomi/Desktop/appropriations-clause-research/memory"
      }
    }
  }
}
```

**Example with actual path (Windows)**:
```json
{
  "mcpServers": {
    "mem-agent": {
      "command": "npx",
      "args": [
        "-y",
        "@driaforall/mem-agent"
      ],
      "env": {
        "MEMORY_PATH": "C:\\Users\\YourName\\Desktop\\appropriations-clause-research\\memory"
      }
    }
  }
}
```

**⚠️ CRITICAL**: 
- Use **absolute paths**, not relative (`~/` or `./`)
- Windows: Use double backslashes `\\` or forward slashes `/`
- Verify path exists before saving

---

#### 3.4 Verify Path is Correct

**macOS/Linux**:
```bash
# This should exist and show files
ls /FULL/PATH/TO/appropriations-clause-research/memory
# Should see: user.md, entities/
```

**Windows**:
```powershell
dir C:\Users\YourName\Desktop\appropriations-clause-research\memory
# Should see: user.md, entities
```

---

### Step 4: Restart Claude Desktop

1. **Quit Claude Desktop completely** (not just close window)
   - macOS: Cmd+Q
   - Windows: Right-click taskbar icon → Quit
   - Linux: Close application

2. **Restart Claude Desktop**

3. **Wait 10-15 seconds** for MCP servers to initialize

---

### Step 5: Test the Connection

**In Claude Desktop chat, type**:
```
Can you access my appropriations-clause-research memory folder?
```

**Expected response**:
> "Yes! I can access your research memory at [path]. I can see your user.md dashboard and the entities directory with propositions, sources, deliverables, etc."

**If Claude says NO**:
- See Troubleshooting section below

---

### Step 6: Verify Functionality

**Test basic operations**:

```
Show me the contents of my user.md dashboard
```

**Expected**: Claude displays dashboard content

```
Create a test source entity:
New case: Test v. Example, 123 U.S. 456 (2024)
Holding: This is a test case
Save in sources/cases/
```

**Expected**: Claude confirms file created

```
Show me the file you just created
```

**Expected**: Claude displays the test case content

**If all tests pass**: ✅ Installation complete!

---

## 🔍 Troubleshooting

### Issue 1: "Claude can't access memory folder"

**Cause**: Incorrect path in config file

**Fix**:
1. Open config file again
2. Copy actual path from terminal:
   ```bash
   # macOS/Linux
   pwd
   cd appropriations-clause-research/memory && pwd
   
   # Windows
   cd
   cd appropriations-clause-research\memory
   ```
3. Paste exact path into config
4. Restart Claude Desktop

---

### Issue 2: "npx: command not found"

**Cause**: Node.js/npm not installed or not in PATH

**Fix**:
```bash
# Check installation
node --version
npm --version

# If not found, reinstall Node.js
# macOS:
brew install node

# Windows: Download from nodejs.org
# Linux: sudo apt-get install nodejs npm
```

After install, restart terminal and try again.

---

### Issue 3: "mem-agent not found"

**Cause**: Package not accessible via npx

**Fix - Try global install instead**:
```bash
npm install -g @driaforall/mem-agent
```

**Then update config** to use global command:
```json
{
  "mcpServers": {
    "mem-agent": {
      "command": "mem-agent",  // Changed from npx
      "args": [],              // Empty args
      "env": {
        "MEMORY_PATH": "/FULL/PATH/TO/memory"
      }
    }
  }
}
```

Restart Claude Desktop.

---

### Issue 4: "Permission denied"

**Cause**: Memory folder not readable/writable

**Fix**:
```bash
# macOS/Linux - make folder writable
chmod -R 755 appropriations-clause-research/memory

# Check permissions
ls -la appropriations-clause-research/
```

---

### Issue 5: Config file won't save

**Cause**: Directory doesn't exist

**Fix**:
```bash
# macOS - create config directory
mkdir -p ~/Library/Application\ Support/Claude

# Linux
mkdir -p ~/.config/Claude

# Then create config file
touch ~/Library/Application\ Support/Claude/claude_desktop_config.json
# Edit file and add configuration
```

---

### Issue 6: MCP server crashes on startup

**Check Claude Desktop logs**:

**macOS**:
```bash
tail -f ~/Library/Logs/Claude/mcp*.log
```

**Windows**:
```
%LOCALAPPDATA%\Claude\logs\
```

**Common errors in logs**:
- `ENOENT: no such file or directory` → Path is wrong
- `MODULE_NOT_FOUND` → mem-agent not installed
- `Permission denied` → Folder permissions issue

---

## 🔒 Security Considerations

### File Permissions
```bash
# Ensure only user can read/write research
chmod 700 appropriations-clause-research/memory
```

### Network Isolation
- mem-agent runs **locally**, no external connections
- Claude API calls only for text generation (not data storage)
- All research stored on local machine

### Backup Strategy
```bash
# Regular backups recommended
rsync -av appropriations-clause-research ~/Backups/

# Or use git
cd appropriations-clause-research
git add memory/
git commit -m "Research backup $(date)"
```

---

## 🔧 Advanced Configuration

### Using Custom mem-agent Installation

If you have a specific mem-agent version or custom build:

```json
{
  "mcpServers": {
    "mem-agent": {
      "command": "/path/to/custom/mem-agent",
      "args": ["--custom-flag"],
      "env": {
        "MEMORY_PATH": "/path/to/memory",
        "CUSTOM_VAR": "value"
      }
    }
  }
}
```

---

### Multiple Projects

To use mem-agent with multiple research projects:

```json
{
  "mcpServers": {
    "mem-agent-project1": {
      "command": "npx",
      "args": ["-y", "@driaforall/mem-agent"],
      "env": {
        "MEMORY_PATH": "/path/to/project1/memory"
      }
    },
    "mem-agent-project2": {
      "command": "npx",
      "args": ["-y", "@driaforall/mem-agent"],
      "env": {
        "MEMORY_PATH": "/path/to/project2/memory"
      }
    }
  }
}
```

In Claude, specify which project:
```
Using mem-agent-project1, show my dashboard
```

---

## 📝 Post-Installation Checklist

After successful installation, verify:

- [ ] Claude Desktop opens without errors
- [ ] Can access memory folder via Claude
- [ ] Can read user.md dashboard
- [ ] Can create test entity file
- [ ] Can search/retrieve entities
- [ ] Researcher has access to START-HERE.md and HOW-TO-USE-THIS-SYSTEM.md

---

## 🎓 Handoff to End User

**After setup is complete**:

1. **Show researcher**:
   - How to open Claude Desktop
   - Where to find START-HERE.md
   - First command to type: `Show me my research dashboard`

2. **Provide**:
   - Path to project folder
   - Link to HOW-TO-USE-THIS-SYSTEM.md
   - Your contact info for technical issues

3. **Test together**:
   - Have researcher add one test source
   - Show them how to retrieve it
   - Confirm they understand daily workflow

---

## 📞 Support Resources

**MCP Documentation**: https://modelcontextprotocol.io/  
**Claude Desktop**: https://claude.ai/  
**mem-agent GitHub**: https://github.com/driaforall/mem-agent  
**Node.js**: https://nodejs.org/

---

## 🔄 Updating

### Update mem-agent
```bash
# If using npx (auto-updates to latest)
npx -y @driaforall/mem-agent --version

# If globally installed
npm update -g @driaforall/mem-agent
```

### Update Claude Desktop
- Claude Desktop auto-updates
- Or download latest from claude.ai

---

**Installation complete!** Researcher can now use the system via START-HERE.md.