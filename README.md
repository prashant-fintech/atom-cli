# Atom CLI Installation Guide

## Option 1: The "Pro" Way (Using pipx)
This is the industry standard for Python tools. It creates a dedicated, isolated environment for your tool but makes the command available globally.

1. **Install pipx** (if you haven't already):
   ```bash
   pip install pipx
   python -m pipx ensurepath
   ```
   (You may need to close and reopen your terminal once after this)

2. **Install your tool globally (in Editable mode)**: Navigate to the folder containing atom-cli and run:

   ```bash
   pipx install -e ./atom-cli
   ```
   Note: The `-e` flag is crucial. It means "Editable." You can still change your code in main.py, and the global atom-init command will update instantly without reinstalling.

## Option 2: The "Standard" Way (Global Pip Install)
If you don't want to use pipx, you can install it directly into your main Python installation.

1. Open your Command Prompt as Administrator (Windows) or use sudo (Linux/Mac).

2. Navigate to your atom-cli folder.

3. Run:

   ```bash
   pip install -e .
   ```
   (Note: Ensure you are not inside a virtual environment when you run this. Type `deactivate` first to be sure).

## Troubleshooting: "Command Not Found" on Windows
If you installed it globally but it still says "command not found," your Python Scripts folder is likely not in your system PATH.

**How to fix it:**

1. Search for "Edit the system environment variables" in the Windows Start menu.

2. Click "Environment Variables".

3. Under "User variables" (top box), find the variable named `Path` and click Edit.

4. Look for a path ending in `\Scripts`. It usually looks like:
   - `C:\Users\Name\AppData\Local\Programs\Python\Python310\Scripts\`
   - Or `C:\Users\Name\AppData\Roaming\Python\Python310\Scripts\`

5. If it's missing, click New and add the path to your Python Scripts folder.

6. Restart your Command Prompt.
