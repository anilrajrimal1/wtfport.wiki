# User Guide

This guide explains how to use `wtfport` to check which processes are using specific TCP or UDP ports on your system.

## Basic Usage

Run `wtfport` with a port number to check its status:

```bash
wtfport 8080
```

### Output Examples

- **Port in Use**:
  ```plaintext
  Port 8080 is in use by `python app.py` (PID 5678) for 2h 15m 30s.
  ```
  This indicates a process (e.g., a Python application) is actively listening on port 8080.

- **Port Free**:
  ```plaintext
  Port 8080 is free and ready for use!
  ```
  This confirms no process is using the specified port.

[!NOTE]
> Run it as `sudo` for better results

## Tips

- **Cross-Platform Compatibility**: `wtfport` works on Linux(tested), macOS, and Windows, but output formats may vary slightly depending on the operating system.
- **Root Privileges**: Some ports (e.g., below 1024) may require `sudo` to access process details:
  ```bash
  sudo wtfport 80
  ```
- **Troubleshooting**: If you encounter errors, ensure `psutil` is installed (`pip install psutil`) and your Python version is 3.9 or higher.

## Need Help?

For additional support, check the [FAQ](FAQ) or open an issue on the [GitHub Issues page](https://github.com/anilrajrimal1/wtfport/issues).
