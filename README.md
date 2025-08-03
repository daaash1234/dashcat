# dashcat

## Overview

dashcat is a simple reverse shell tool that reads and writes data across network connections using the TCP protocol.
It comes in two versions, Python (`dashcat.py`) and PowerShell (`dashcat.ps1`), both of which can operate in server (listen) mode and client (connect) mode.

## Features

-   **Server Mode**: Listens for an incoming connection on a specified port. Once a connection is established, it sends commands to the client and receives the execution results.
-   **Client Mode**: Connects to a specified server host and port. After connecting, it executes commands received from the server and returns the results.

## Usage

### Python Version (`dashcat.py`)

#### Server Mode (Listener)

In a terminal, run the following command to listen for a client connection on a specific port (e.g., `4444`).

```bash
python3 dashcat.py -l -p 4444
```

#### クライアントモード (接続側)

In another terminal, run the following command to connect to the server (e.g., at 127.0.0.1 on port 4444).

```bash
python3 dashcat.py -t 127.0.0.1 -p 4444
```

---

### PowerShell Version (`dashcat.ps1`)

#### Note: Regarding Execution Policy

If you are running a PowerShell script for the first time, the execution policy might block it. If so, run the following command to temporarily change the execution policy for the current session.

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

#### サーバーモード (待ち受け側)

Run the following command in the PowerShell console to wait for connections from clients on the specified port (e.g., `4444`).

```powershell
.\dashcat.ps1 -Listen -Port 4444
```

#### クライアントモード (接続側)

Run the following command in another PowerShell console to connect to the server (e.g., port `4444` on `127.0.0.1`).

```powershell
.\dashcat.ps1 -Target 127.0.0.1 -Port 4444
```
