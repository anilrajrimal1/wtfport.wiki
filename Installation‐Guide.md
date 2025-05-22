# Installation Guide

This guide covers how to install `wtfport` on your system. Choose the method that best suits your environment.

## Requirements

- **Python**: Version 3.9 or higher
- **Dependencies**: `psutil` (automatically installed via PyPI)
- **Operating System**: Linux, macOS, or Windows

## Installation Methods

### 1. From PyPI
The easiest way to install `wtfport` is via pip:

```bash
pip install wtfport-cli
```

Verify the installation:
```bash
wtfport --version
```

### 2. From Debian Package
For Debian-based systems (e.g., Ubuntu), use the `.deb` package:

1. Download the latest `.deb` file from the [GitHub Releases page](https://github.com/anilrajrimal1/wtfport/releases).
2. Install the package:
   ```bash
   sudo dpkg -i wtfport_1.0.0-1_all.deb
   ```
3. If dependencies are missing, resolve them:
   ```bash
   sudo apt-get install -f
   ```

### 3. From Source
To install from source for development or customization:

1. Clone the repository:
   ```bash
   git clone https://github.com/anilrajrimal1/wtfport.git
   cd wtfport
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Install `wtfport`:
   ```bash
   pip install .
   ```

### 4. Virtual Environment (Recommended)
To avoid conflicts with other Python packages, use a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install wtfport-cli
```

## Troubleshooting

- **Permission Errors**: Ensure you have write permissions for your Python environment or use `sudo` for system-wide installations.
- **Missing `psutil`**: Install manually with `pip install psutil`.
- **Python Version**: Verify your Python version with `python --version`. Upgrade if below 3.9.

For further assistance, visit the [FAQ](FAQ) or the [GitHub Issues page](https://github.com/anilrajrimal1/wtfport/issues).