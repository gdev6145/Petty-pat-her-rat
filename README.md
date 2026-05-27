# Petty Pat Her RAT

A Remote Access Tool (RAT) for remote device management and control.

## Overview

This project provides a client-server architecture for remote access to targeted devices with the following capabilities:
- Remote command execution
- File transfer
- System information gathering
- Real-time monitoring
- Secure communication

## Project Structure

```
petty-pat-her-rat/
├── server/              # Command & control server
├── client/              # Client agent for target devices
├── shared/              # Shared utilities and protocols
├── config/              # Configuration files
└── docs/                # Documentation
```

## Getting Started

### Requirements
- Python 3.8+
- pip (Python package manager)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/gdev6145/petty-pat-her-rat.git
cd petty-pat-her-rat
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running the Server

```bash
python server/main.py
```

### Running the Client

```bash
python client/main.py --server <SERVER_IP> --port <PORT>
```

## Features

- **Remote Command Execution**: Execute commands on target devices
- **File Transfer**: Upload/download files securely
- **System Monitoring**: Monitor CPU, memory, disk usage
- **Device Information**: Gather hardware and OS information
- **Secure Communication**: Encrypted communication between server and clients

## Architecture

### Server
- Listens for incoming client connections
- Manages multiple client sessions
- Sends commands and receives responses
- Logs all activities

### Client
- Connects to the command server
- Executes received commands
- Reports system information
- Transfers files

## Configuration

See `config/` directory for configuration templates and setup instructions.

## Security

⚠️ **WARNING**: This tool should only be used for legitimate purposes with proper authorization. Unauthorized access to computer systems is illegal.

## License

MIT License - See LICENSE file for details

## Contributing

Contributions are welcome! Please see CONTRIBUTING.md for guidelines.
