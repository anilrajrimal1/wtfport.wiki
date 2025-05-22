# FAQ

This page answers frequently asked questions about `wtfport`. If your question isn’t covered, please open an issue on the [GitHub Issues page](https://github.com/anilrajrimal1/wtfport/issues).

## General

### What is `wtfport`?
`wtfport` is a command-line tool that identifies processes using specific TCP or UDP ports on your system, helping with network debugging and port management.

### Which platforms are supported?
`wtfport` is compatible with Linux (tested), macOS, and Windows. 

## Installation

### Why am I getting a "command not found" error after installing?
Ensure `wtfport` is in your system’s PATH. If installed via pip, try:
```bash
pip install wtfport-cli --user
```
Or activate your virtual environment if used.

### How do I install `psutil` manually?
Run:
```bash
pip install psutil
```

## Usage

### Why does `wtfport` require `sudo` for some ports?
Ports below 1024 are privileged and may require root privileges to access process details. Use:
```bash
sudo wtfport 80
```

### Can I check multiple ports at once?
Yes, list ports separated by spaces:
```bash
wtfport 80 443 8080
```

### What if a port is free but I expected a process?
Verify the process is running and listening on the correct port. Use tools like `netstat` or `ss` for additional diagnostics.

## Contributing

### How can I contribute to `wtfport`?
See the [Contributing Guidelines](https://github.com/anilrajrimal1/wtfport/blob/master/CONTRIBUTING.md) for steps on reporting issues, suggesting features, or submitting code.

### Where can I report a bug?
File an issue on the [GitHub Issues page](https://github.com/anilrajrimal1/wtfport/issues) with details about the bug and how to reproduce it.

## Still Need Help?

Check the [User Guide](User-Guide) or [Installation Guide](Installation-Guide) for more details, or contact us via the [GitHub Issues page](https://github.com/anilrajrimal1/wtfport/issues).