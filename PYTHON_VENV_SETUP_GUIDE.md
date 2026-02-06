# Complete Python Virtual Environment Setup Guide

⚠️ **THIS GUIDE IS FOR PYTHON PROJECTS ONLY**
- ✅ Works for: Flask, Django, FastAPI, data science, scripts, etc.
- ❌ Does NOT work for: JavaScript/Node.js, Java, C#, Go, Rust, PHP, etc.

**Bookmark this guide** — refer to it whenever you start a new Python project.

---

## Table of Contents
1. [Quick Start](#quick-start)
2. [Step-by-Step Setup](#step-by-step-setup)
3. [Managing Multiple Projects](#managing-multiple-projects)
4. [VS Code Configuration](#vs-code-configuration)
5. [Troubleshooting](#troubleshooting)
6. [Common Commands Reference](#common-commands-reference)

---

## Quick Start

For any **new project**, run these 5 commands in order:

```powershell
# 1. Create virtual environment
python -m venv env

# 2. Activate it
.\env\Scripts\Activate.ps1

# 3. Upgrade pip (recommended)
python -m pip install --upgrade pip

# 4. Install your packages
pip install flask flask-sqlalchemy

# 5. Create requirements.txt (to save what you installed)
pip freeze > requirements.txt
```

**That's it.** Your environment is ready. Now go to [VS Code Configuration](#vs-code-configuration).

---

## Step-by-Step Setup

### 1. Create a Virtual Environment

**Option A: Using `venv` (built-in, RECOMMENDED)**
```powershell
python -m venv env
```

**Option B: Using `virtualenv` (requires installation)**
```powershell
python -m virtualenv env
```

**Both create the same thing** — a folder named `env` containing an isolated Python installation.

### 2. Activate the Virtual Environment

⚠️ **IMPORTANT: Choose the command for YOUR operating system. Do NOT mix them.**

**On Windows (PowerShell) — USE THIS:**
```powershell
.\env\Scripts\Activate.ps1
```

**On Windows (Command Prompt) — OR USE THIS:**
```cmd
env\Scripts\activate.bat
```

**On Mac/Linux — USE THIS (NOT for Windows):**
```bash
source env/bin/activate
```

❌ **WRONG for Windows:** `source env/bin/activate` will NOT work on Windows. Only use it on Mac/Linux.

**You'll know activation worked when your prompt shows:**
```
(env) C:\Users\yamas\OneDrive\Task Manager with falsk>
```

The `(env)` prefix means you're inside the virtual environment.

### 3. Install Packages

Once activated, install whatever you need:

```powershell
pip install flask
pip install flask-sqlalchemy
pip install requests
# etc.
```

All packages go **into the `env` folder**, not your system Python.

### 4. Save Your Environment (IMPORTANT)

After installing packages, always save them to `requirements.txt`:

```powershell
pip freeze > requirements.txt
```

This file lists all installed packages. **Commit this to your project.** Next time someone (or you) works on the project:

```powershell
pip install -r requirements.txt
```

### 5. Deactivate (When Done)

```powershell
deactivate
```

Your prompt will return to normal.

---

## Managing Multiple Projects

**Each project should have its own virtual environment.**

### Project Structure Example

```
C:\Users\yamas\OneDrive\
├── Task Manager with flask/
│   ├── env/                 ← Virtual environment for this project
│   ├── app.py
│   ├── requirements.txt
│   └── ...
│
├── Another Project/
│   ├── env/                 ← Different virtual environment
│   ├── main.py
│   ├── requirements.txt
│   └── ...
│
└── Yet Another Project/
    ├── env/                 ← Another isolated environment
    ├── script.py
    ├── requirements.txt
    └── ...
```

### Switching Between Projects

```powershell
# Leave current project's venv
deactivate

# Go to another project folder
cd "C:\Users\yamas\OneDrive\Another Project"

# Activate its venv
.\env\Scripts\Activate.ps1

# Install (or reinstall) from requirements.txt
pip install -r requirements.txt
```

**Each project's packages are isolated. No conflicts.**

---

## VS Code Configuration

**This is the part that fixes the "warning" problem.**

### Method 1: Automatic (VS Code does it for you)

1. Open your project folder in VS Code.
2. Open any Python file (e.g., `app.py`).
3. Look at the **bottom-right corner** — you'll see a Python version indicator like:
   ```
   3.14 (env)  ← Click here
   ```
4. **Click it** and select the environment from the dropdown:
   ```
   ./env/Scripts/python.exe
   ```
5. **Done.** VS Code is now using your venv Python.

### Method 2: Manual (Using settings.json)

1. Press `Ctrl + Shift + P` in VS Code.
2. Type: **Preferences: Open Settings (JSON)**
3. Add this to your `.vscode/settings.json`:

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/env/Scripts/python.exe",
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": true
}
```

4. Save. **Done.**

### Method 3: Using `.vscode/settings.json` (Permanent, Shareable)

Create a `.vscode` folder in your project root, then create `settings.json` inside:

**File: `.vscode/settings.json`**
```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/env/Scripts/python.exe",
  "python.linting.enabled": true,
  "[python]": {
    "editor.defaultFormatter": "ms-python.python",
    "editor.formatOnSave": true
  }
}
```

**Benefit:** When you or someone else opens this project, VS Code automatically uses the correct venv.

### Verify Configuration

After setting it, **reload VS Code** to confirm:

1. `Ctrl + Shift + P` → **Developer: Reload Window**
2. Open a Python file.
3. Bottom-right should show: `3.14 (env)` or similar.
4. **Warnings should disappear.**

---

## Troubleshooting

### Problem 1: `virtualenv` command not found

**Cause:** `virtualenv` is a third-party tool, not built into Python.

**Solution:**
```powershell
# Option A: Install it globally
python -m pip install virtualenv

# Option B: Use built-in venv instead (RECOMMENDED)
python -m venv env
```

### Problem 2: Activate script doesn't work

**Most Common Cause:** Using the WRONG activation command for your OS.

**Solution — Check your OS:**
- **Windows PowerShell:** `.\env\Scripts\Activate.ps1` (NOT `source env/bin/activate`)
- **Windows Command Prompt:** `env\Scripts\activate.bat`
- **Mac/Linux:** `source env/bin/activate` (NOT PowerShell command above)

**If you're on Windows and got "source: The term 'source' is not recognized":**
- You copied a Mac/Linux command. Use `.\env\Scripts\Activate.ps1` instead.

**If PowerShell says "cannot be loaded because running scripts is disabled":**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\env\Scripts\Activate.ps1
```

### Problem 3: "Flask module not found" warning in VS Code

**Cause:** VS Code is pointing to the wrong Python (system Python, not venv).

**Solution:**
1. Click the Python version in bottom-right.
2. Select `./env/Scripts/python.exe`.
3. Reload the window (`Ctrl + Shift + P` → Reload).

### Problem 4: Package installed but not found

**Cause:** You installed it in system Python, not your venv.

**Solution:**
```powershell
# Verify which Python is active
python -c "import sys; print(sys.executable)"

# Expected output: C:\...\env\Scripts\python.exe

# If not, activate your venv
.\env\Scripts\Activate.ps1
```

### Problem 5: "No module named pip"

**Cause:** Corrupted venv or pip not installed.

**Solution:** Recreate the venv:
```powershell
# Delete old environment
rmdir env -Recurse

# Create fresh one
python -m venv env

# Activate and reinstall
.\env\Scripts\Activate.ps1
pip install -r requirements.txt
```

---

## Common Commands Reference

### Activation/Deactivation

| Command | OS | What it does |
|---------|-----|------------|
| `.\env\Scripts\Activate.ps1` | Windows PowerShell | Activate venv |
| `env\Scripts\activate.bat` | Windows Command Prompt | Activate venv |
| `source env/bin/activate` | Mac/Linux | Activate venv |
| `deactivate` | All OS | Exit venv |

⚠️ **Don't mix OS commands!** Windows: use `.\env\Scripts\Activate.ps1`. Mac/Linux: use `source env/bin/activate`.

### Package Management

| Command | What it does |
|---------|------------|
| `pip install package_name` | Install a package |
| `pip install -r requirements.txt` | Install all packages from file |
| `pip list` | Show all installed packages |
| `pip freeze > requirements.txt` | Save all packages to file |
| `pip uninstall package_name` | Remove a package |
| `pip show package_name` | Show package details |

### Checking Your Environment

| Command | What it does |
|---------|------------|
| `python --version` | Show Python version |
| `python -c "import sys; print(sys.executable)"` | Show which Python is active |
| `python -m pip --version` | Show pip version |
| `echo $env:VIRTUAL_ENV` | Show active venv path |

### Creating/Deleting Environments

| Command | What it does |
|---------|------------|
| `python -m venv env` | Create venv named `env` |
| `python -m venv env --upgrade-deps` | Create venv with latest pip/setuptools |
| `rmdir env -Recurse` | Delete entire venv folder |

---

## Real-World Workflow Example

### Day 1: Start New Project

```powershell
# Create project folder
mkdir "C:\Users\yamas\OneDrive\My New App"
cd "C:\Users\yamas\OneDrive\My New App"

# Create virtual environment
python -m venv env

# Activate it
.\env\Scripts\Activate.ps1

# Install packages
pip install flask flask-sqlalchemy python-dotenv

# Save them
pip freeze > requirements.txt

# Create your app
# ... write app.py, routes, etc ...
```

### Day 2: Same Project, Continue Work

```powershell
# Go to project folder
cd "C:\Users\yamas\OneDrive\My New App"

# Activate venv
.\env\Scripts\Activate.ps1

# Continue working
python app.py
```

### Day 3: New Project, Different Stack

```powershell
# Leave old project
deactivate

# Go to new project
mkdir "C:\Users\yamas\OneDrive\Data Analysis"
cd "C:\Users\yamas\OneDrive\Data Analysis"

# Create NEW venv (separate from other project)
python -m venv env

# Activate NEW venv
.\env\Scripts\Activate.ps1

# Install DIFFERENT packages
pip install pandas numpy jupyter

# Save them
pip freeze > requirements.txt

# Configure VS Code to use this venv's Python
# (Click Python version in bottom-right → select ./env/Scripts/python.exe)
```

**Key Point:** Each project has its own `env` folder and `requirements.txt`. They never interfere with each other.

---

## Quick Checklist for New Projects

Use this every time you start a project:

- [ ] Create folder for project
- [ ] Create `env` with `python -m venv env`
- [ ] Activate with `.\env\Scripts\Activate.ps1`
- [ ] Install packages with `pip install ...`
- [ ] Save with `pip freeze > requirements.txt`
- [ ] Open project in VS Code
- [ ] Click Python version (bottom-right) → select `./env/Scripts/python.exe`
- [ ] Reload VS Code (`Ctrl + Shift + P` → Reload)
- [ ] Create `.vscode/settings.json` with venv path (optional but recommended)
- [ ] Start coding!

---

## Tips & Best Practices

1. **Always commit `requirements.txt`**, never commit the `env` folder.
2. **Add `env/` to `.gitignore`** if using Git:
   ```
   env/
   .venv/
   venv/
   ```

3. **For production,** use `requirements.txt` to recreate identical environments.

4. **Use `.env` files** for secrets (install `python-dotenv`):
   ```python
   from dotenv import load_dotenv
   load_dotenv()
   api_key = os.getenv('API_KEY')
   ```

5. **Consider `pip-tools`** for managing dependencies in large projects:
   ```powershell
   pip install pip-tools
   ```

6. **Use IDE shortcuts:** In VS Code, press `Ctrl + ` ` (backtick) to open integrated terminal — it auto-activates the venv!

---

## Need Help?

If you get stuck:

1. **Check your prompt** — does it show `(env)`? If not, activate.
2. **Check Python:** `python -c "import sys; print(sys.executable)"` — should point to `env\Scripts\python.exe`.
3. **Check VS Code:** Bottom-right should show venv Python. Click it and select correct one.
4. **Reload VS Code:** `Ctrl + Shift + P` → Reload Window.
5. **Reinstall packages:** 
   ```powershell
   deactivate
   rmdir env -Recurse
   python -m venv env
   .\env\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

---

## Important Notes

### This is for Python ONLY

This guide is **ONLY for Python projects.** Different languages use different package managers:

| Language | Package Manager | Config File |
|----------|---|---|
| **Python** | pip + venv | requirements.txt |
| **JavaScript/Node.js** | npm / yarn / pnpm | package.json |
| **Java** | Maven / Gradle | pom.xml, build.gradle |
| **C#/.NET** | NuGet | .csproj, packages.config |
| **PHP** | Composer | composer.json |
| **Ruby** | Bundler | Gemfile |
| **Go** | Go modules | go.mod, go.sum |
| **Rust** | Cargo | Cargo.toml |

### Operating System Matters

Commands differ by OS. **Especially important:** Never use Mac/Linux `source` commands on Windows and vice versa.

---

**Saved this for later? Good. Keep it bookmarked.** 📌
