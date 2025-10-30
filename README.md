# React Workspaces Project

A beginner-friendly guide to understanding npm workspaces through a practical React project example.

## Table of Contents

- [What is This Project?](#what-is-this-project)
- [Project Structure](#project-structure)
- [What Are npm Workspaces?](#what-are-npm-workspaces)
- [How It Works: The Complete Flow](#how-it-works-the-complete-flow)
- [Key Concepts Explained](#key-concepts-explained)
- [Setup Instructions](#setup-instructions)
- [Development Workflow](#development-workflow)
- [Common Issues & Solutions](#common-issues--solutions)
- [Important Files Explained](#important-files-explained)

---

## What is This Project?

This is a **monorepo** (multiple packages in one repository) that demonstrates npm workspaces by creating:

- A `header` component package
- A `footer` component package
- A `main-app` that uses both components

**The Goal:** Understand how packages can depend on each other locally without publishing to npm.

---

## Project Structure

```
react-workspaces/
├── package.json                 # Root workspace configuration
├── package-lock.json            # Records where packages are resolved from
├── node_modules/                # Shared dependencies + symlinks
│   ├── react/                   # Installed once, shared by all packages
│   ├── react-dom/
│   ├── vite/
│   ├── header -> ../packages/header    # SYMLINK to local package
│   └── footer -> ../packages/footer    # SYMLINK to local package
└── packages/
    ├── header/
    │   ├── package.json         # Defines "header" package
    │   └── index.js             # The actual Header component
    ├── footer/
    │   ├── package.json         # Defines "footer" package
    │   └── index.js             # The actual Footer component
    └── main-app/
        ├── package.json         # Depends on "header" and "footer"
        ├── vite.config.js
        ├── index.html
        └── src/
            └── main.jsx         # Imports Header and Footer
```

---

## What Are npm Workspaces?

### The Problem They Solve

**Without workspaces:**

```
header-package/
├── node_modules/        # React installed here
└── package.json

footer-package/
├── node_modules/        # React installed AGAIN
└── package.json

main-app/
├── node_modules/        # React installed AGAIN
└── package.json
```

**Problems:**

- Dependencies duplicated 3 times (wasted space)
- Can't easily test local changes without publishing to npm
- Need manual `npm link` commands
- Hard to keep versions in sync

### With Workspaces

```
react-workspaces/
├── node_modules/        # React installed ONCE, shared by all
│   ├── react/
│   ├── header -> ../packages/header    # Symlink
│   └── footer -> ../packages/footer    # Symlink
└── packages/
    ├── header/
    ├── footer/
    └── main-app/
```

**Benefits:**

- Dependencies installed once
- Packages automatically linked
- Changes reflect immediately
- Easy to develop and test

---

## How It Works: The Complete Flow

### 1. Root Configuration

**File:** `package.json` (root)

```json
{
  "name": "react-workspaces",
  "version": "1.0.0",
  "private": true,
  "workspaces": ["packages/*"]
}
```

**What this means:**

- `"private": true` - This workspace won't be published to npm
- `"workspaces": ["packages/*"]` - All folders in `packages/` are managed together

### 2. Package Definition

**File:** `packages/header/package.json`

```json
{
  "name": "header",
  "version": "1.0.0",
  "main": "index.js"
}
```

**What this means:**

- Package name is "header"
- When imported, load the file specified in `"main"` (index.js)

### 3. Declaring Dependencies

**File:** `packages/main-app/package.json`

```json
{
  "name": "main-app",
  "dependencies": {
    "header": "*",
    "footer": "*",
    "react": "^18.0.0"
  }
}
```

**What `"header": "*"` means:**

- "I need a package called 'header'"
- `"*"` means "any version" - use the local workspace version
- npm will create a symlink instead of downloading from npm registry

### 4. The Magic: npm install

When you run `npm install` at the root:

```bash
cd react-workspaces
npm install
```

**What happens:**

1. npm scans all packages in `packages/*`
2. Installs all dependencies in one `node_modules/` at the root
3. **Creates symlinks** for workspace packages:
   ```
   node_modules/header -> ../packages/header
   node_modules/footer -> ../packages/footer
   ```
4. Records this in `package-lock.json`:
   ```json
   "node_modules/header": {
     "resolved": "packages/header",
     "link": true
   }
   ```

### 5. Module Resolution When Importing

**File:** `packages/main-app/src/main.jsx`

```javascript
import Header from "header";
import Footer from "footer";
```

**Resolution chain:**

```
import Header from 'header'
         ↓
Node.js looks for 'header' in node_modules/
         ↓
Finds: node_modules/header (it's a symlink!)
         ↓
Follows symlink → packages/header/
         ↓
Reads packages/header/package.json
         ↓
Checks "main": "index.js"
         ↓
Loads packages/header/index.js
         ↓
Returns the Header component
```

### 6. Hot Module Replacement (HMR)

When you change `packages/header/index.js` while the dev server is running:

```
Edit packages/header/index.js
         ↓
Vite detects file change (HMR)
         ↓
Recompiles the Header component
         ↓
Browser updates WITHOUT full page reload
```

**Note:** Changes to `package.json` files require server restart!

---

## Key Concepts Explained

### 1. Symlinks (Symbolic Links)

A symlink is like a shortcut that points to another location.

```bash
# Check if it's a symlink
ls -la node_modules/ | grep header

# Output shows:
# lrwxr-xr-x  header -> ../packages/header
#            ↑ This arrow means "points to"
```

**In simple terms:**

- `node_modules/header` doesn't contain actual files
- It's a pointer to `packages/header`
- When you open it, you're actually opening `packages/header`

### 2. The "main" Field

**File:** `packages/header/package.json`

```json
{
  "name": "header",
  "main": "index.js"
}
```

**What it does:**

- Tells Node.js which file to load when you `import 'header'`
- Default is `index.js`, but you can specify any file
- If you have `Header.jsx`, set `"main": "Header.jsx"`

### 3. package-lock.json Entries

```json
"node_modules/header": {
  "resolved": "packages/header",
  "link": true
}
```

**What each field means:**

- `"resolved"` - Where the package is located (local path, not npm URL)
- `"link": true` - It's a symlink, not a regular downloaded package

**Compare with regular npm package:**

```json
"node_modules/react": {
  "version": "18.0.0",
  "resolved": "https://registry.npmjs.org/react/-/react-18.0.0.tgz",
  "integrity": "sha512-..."
}
```

### 4. Dependency Versions: "\*" vs "^18.0.0"

```json
{
  "dependencies": {
    "header": "*", // Workspace package - any version
    "react": "^18.0.0" // External package - specific version range
  }
}
```

**`"header": "*"`**

- Means: "Use whatever version exists in the workspace"
- npm automatically links to `packages/header`

**`"react": "^18.0.0"`**

- Means: "Download from npm registry, version 18.x.x"
- npm installs from npmjs.com

### 5. "private": true

**File:** Root `package.json`

```json
{
  "private": true,
  "workspaces": ["packages/*"]
}
```

**Why it's required:**

- Prevents accidentally publishing the entire workspace to npm
- Workspaces are meant for development, not distribution
- Each individual package can still be published separately

---

## Setup Instructions

### From Scratch

```bash
# 1. Create project
mkdir react-workspaces
cd react-workspaces

# 2. Initialize npm
npm init -y

# 3. Configure as workspace
# Edit package.json and add:
# "private": true,
# "workspaces": ["packages/*"]

# 4. Create package folders
mkdir -p packages/header
mkdir -p packages/footer
mkdir -p packages/main-app

# 5. Create package.json for each package
# (See structure above)

# 6. Install all dependencies
npm install

# 7. Run the app
cd packages/main-app
npm run dev
```

### Clone Existing Project

```bash
# 1. Clone repository
git clone <your-repo-url>
cd react-workspaces

# 2. Install everything (including workspace links)
npm install

# 3. Run the app
cd packages/main-app
npm run dev
```

---

## Development Workflow

### Making Changes to Components

**Scenario:** Update the Header component

```bash
# 1. Edit the component
# packages/header/index.js

# 2. Save the file
# Changes appear immediately in main-app (HMR)

# No need to:
# - Republish the package
# - Reinstall dependencies
# - Run npm link
# - Restart the server
```

### Adding a New Dependency to a Package

**Add dependency to header package:**

```bash
# From root directory
npm install lodash -w packages/header
```

The `-w` flag means "install in this specific workspace package"

### Adding a New Package to the Workspace

```bash
# 1. Create package folder
mkdir packages/new-component

# 2. Create package.json
cd packages/new-component
npm init -y

# 3. Back to root and install
cd ../..
npm install

# 4. Use in main-app
# Edit packages/main-app/package.json
# Add: "new-component": "*"

# 5. Reinstall to create symlink
npm install
```

### Running Scripts Across All Packages

```bash
# Run "test" script in all packages
npm run test --workspaces

# Run "build" in specific package
npm run build -w packages/header
```

---

## Common Issues & Solutions

### Issue 1: "Cannot find module 'header'"

**Cause:** Symlinks not created

**Solution:**

```bash
# From root directory
npm install
```

### Issue 2: Changes to package.json Don't Apply

**Cause:** Dev server doesn't watch package.json files

**Solution:**

```bash
# Stop server (Ctrl+C)
npm run dev  # Restart
```

### Issue 3: Changes to Code Don't Show Up

**Cause:** Usually a caching issue

**Solution:**

```bash
# Hard refresh in browser
# Ctrl+Shift+R (Windows/Linux)
# Cmd+Shift+R (Mac)

# Or restart dev server
```

### Issue 4: Multiple Copies of React

**Cause:** Some packages installed React locally

**Solution:**

```bash
# Remove all node_modules in packages
rm -rf packages/*/node_modules

# Reinstall from root
npm install
```

### Issue 5: "link": true Not in package-lock.json

**Cause:** Workspace not configured properly

**Check:**

1. Root `package.json` has `"workspaces": ["packages/*"]`
2. Root `package.json` has `"private": true`
3. Dependencies use `"*"` or `"workspace:*"`

---

## Important Files Explained

### Root package.json

```json
{
  "name": "react-workspaces",
  "private": true, // Required for workspaces
  "workspaces": ["packages/*"] // Defines workspace packages
}
```

**Purpose:** Configures the workspace and prevents accidental publishing

### packages/header/package.json

```json
{
  "name": "header", // Package name (used in imports)
  "version": "1.0.0", // Package version
  "main": "index.js" // Entry point (what gets loaded)
}
```

**Purpose:** Defines the header package and its entry point

### packages/main-app/package.json

```json
{
  "name": "main-app",
  "dependencies": {
    "header": "*", // Use local workspace version
    "footer": "*", // Use local workspace version
    "react": "^18.0.0" // Download from npm registry
  }
}
```

**Purpose:** Declares dependencies on workspace packages and external packages

### package-lock.json

```json
"node_modules/header": {
  "resolved": "packages/header",  // Local path, not npm URL
  "link": true                     // It's a symlink
}
```

**Purpose:** Records where packages come from and locks versions

### vite.config.js

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
});
```

**Purpose:** Configures Vite bundler to work with React

---

## Testing Your Understanding

Try these experiments:

### Experiment 1: Verify Symlinks

```bash
# Check symlinks exist
ls -la node_modules/ | grep -E 'header|footer'

# Follow a symlink
readlink node_modules/header
# Should output: ../packages/header
```

### Experiment 2: Break the "main" Field

```bash
# 1. Edit packages/header/package.json
# Change "main": "index.js" to "main": "doesntexist.js"

# 2. Restart server
# You'll get an error!

# 3. Fix it back to "main": "index.js"
```

### Experiment 3: See Hot Reload in Action

```bash
# 1. Start server
cd packages/main-app
npm run dev

# 2. Edit packages/header/index.js
# Change the text inside <h1>

# 3. Watch browser update immediately (no refresh needed)
```

### Experiment 4: Check package-lock.json

```bash
# Search for workspace packages
cat package-lock.json | grep -A 3 '"node_modules/header"'

# Look for:
# "resolved": "packages/header"
# "link": true
```

---

## Additional Resources

### Official Documentation

- [npm Workspaces](https://docs.npmjs.com/cli/v8/using-npm/workspaces)
- [Node.js Module Resolution](https://nodejs.org/api/modules.html)

### Key Takeaways

1. **Workspaces = Multiple packages in one repo**
2. **Symlinks = Shortcuts that connect packages**
3. **"main" field = Entry point for your package**
4. **"\*" version = Use local workspace version**
5. **One node_modules = Shared dependencies**
6. **No npm publish needed = Develop locally**

---

## Questions?

If you're confused about any concept, try:

1. Check the symlinks with `ls -la node_modules/`
2. Look at `package-lock.json` for "link": true entries
3. Read the "main" field in each package's package.json
4. Trace the import chain manually

**Remember:** The magic happens when `npm install` creates symlinks that connect your packages together!
