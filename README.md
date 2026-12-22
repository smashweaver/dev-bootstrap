# 🚀 Personal Shell Scripts

A collection of personal utility scripts for automating environment setup, tool updates, and project initialization, specifically written for my **Pop!_OS** machine.

> [!IMPORTANT]
> These scripts are tailored for Pop!_OS / Ubuntu environments and may require adjustments for other distributions.

---

## 🛠️ Main Scripts (Tracked)

### 🐍 Python Development
*   **`py-new`**: Automatically initializes a new Python project.
    *   Resolves the latest stable Python version via `pyenv`.
    *   Sets up a local `pyenv` environment.
    *   Initializes a new `uv` project.

### 🌐 Tool Updaters
*   **`update-golang`**: Installs or updates Go to the latest stable version (or a specific version).
    *   Handles architecture detection (`amd64`/`arm64`).
    *   Cleans up old installations in `/usr/local/go`.
    *   Updates `~/.profile` with appropriate paths.
*   **`update-vscode`**: Checks for the latest `.deb` release of VS Code and updates it.
    *   Compares current version with VS Code API.
    *   Automates `dpkg` installation and cleanup.
*   **`update-gemini`**: Installs or updates the `@google/gemini-cli` using **Volta**.
*   **`update-pi`**: Installs or updates the `@earendil-works/pi-coding-agent` using **Volta**.
*   **`update-wp-env`**: Installs or updates the `@wordpress/env` local development environment using **Volta**.


---

## 🚀 Getting Started

### Prerequisites
Some scripts require specific tools to be installed:
- [Volta](https://volta.sh) (for `update-gemini` and `update-wp-env`)
- [pyenv](https://github.com/pyenv/pyenv) (for `py-new`)
- [uv](https://github.com/astral-sh/uv) (for `py-new`)

### Usage
1. Make sure the scripts are executable:
   ```bash
   chmod +x *
   ```
2. Run any script directly:
   ```bash
   ./update-golang
   ```

---

## 📝 License
Feel free to use and modify these for your own personal environment!
