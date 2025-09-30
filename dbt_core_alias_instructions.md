# How to Set Up a `dbtcore` Alias

This lets you run `dbtcore run` instead of `dbt run` to use your local dbt Core installation.

### This is a bit of a pain to do but if you want to alias dbt core like I have done in the video follow the below instructions 

## Step 1: Find Your Shell Type

Run this command:
```bash
echo $SHELL
```

- If you see `/bin/zsh` → you use zsh (most Mac users)
- If you see `/bin/bash` → you use bash

## Step 2: Install Oh My Zsh (Optional but Recommended)

If you don't have Oh My Zsh installed, run this command:
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## Step 3: Open Your Config File

**For zsh users (most common):**
```bash
open ~/.zshrc
```

**For bash users:**
```bash
open ~/.bashrc
```

## Step 4: Add These Lines

Add these 3 lines to the bottom of your file:

**Option A: If you installed dbt manually under your user directory:**
```bash
# dbt Core alias setup
export PATH=/Users/YOUR_USERNAME/dbtcore/bin:$PATH
alias dbtcore="/Users/YOUR_USERNAME/dbtcore/bin/dbt"
```

**Option B: If you installed dbt via pip (most common):**
```bash
# dbt Core alias setup
export PATH="$HOME/Library/Python/3.9/bin:$PATH"
alias dbtcore="$HOME/Library/Python/3.9/bin/dbt"
```

**Important:** 
- For Option A: Replace `YOUR_USERNAME` with your actual username
- For Option B: Replace `3.9` with your Python version if different (e.g., `3.10`, `3.11`, etc.)

## Step 5: Save and Reload

1. Save the file (Cmd+S)
2. Close the file
3. Run this command to reload:

**For zsh:**
```bash
source ~/.zshrc
```

**For bash:**
```bash
source ~/.bashrc
```

## Step 6: Test It

Run this to make sure it works:
```bash
dbtcore --version
```

You should see your dbt Core version info.

## Now You Can Use It!

Instead of `dbt run`, use:
```bash
dbtcore run
dbtcore test
dbtcore compile
```

## Need Help?

- **"Command not found"** → Make sure you:
  - Used the correct installation path (Option A or B from Step 4)
  - Replaced `YOUR_USERNAME` with your actual username (Option A)
  - Used the correct Python version (Option B)
- **"Permission denied"** → Run one of these based on your installation:
  - Option A: `chmod +x /Users/YOUR_USERNAME/dbtcore/bin/dbt`
  - Option B: `chmod +x $HOME/Library/Python/3.9/bin/dbt`
- **Still not working?** → Check that the dbt executable actually exists:
  - Option A: `/Users/YOUR_USERNAME/dbtcore/bin/dbt`
  - Option B: `$HOME/Library/Python/3.9/bin/dbt`

That's it! 🎉
