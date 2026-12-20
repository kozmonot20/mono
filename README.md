# Monero Python Experiment

## Project Overview

This repository contains `monero.py`, a Python network and loop experiment. Despite its mining-themed output, the committed code does **not implement Monero/XMR mining**:

- It connects to `gulf.moneroocean.stream` on TCP port `10128`.
- It sends a Stratum-like JSON `login` request.
- It ignores the login response and any mining-job data.
- It creates synthetic strings such as `KozmoBlock_<nonce>`.
- It hashes those strings locally with SHA-256.
- It prints a success message when a synthetic SHA-256 result begins with `0000`.

The script does not perform Monero proof-of-work, parse an XMR pool job, submit a valid XMR share, or receive credited mining rewards.

## Features

- Standard-library TCP connection
- JSON login payload construction
- Printed connection and login status
- Synthetic SHA-256 loop
- Periodic sleep intended to reduce loop intensity
- Keyboard interrupt handling

## Repository File

| File | Purpose |
| --- | --- |
| `monero.py` | Experimental TCP/login and synthetic hash loop |
| `LICENSE` | Project license |
| `.gitattributes` | Git attributes configuration |

## Requirements

- Python 3.8 or newer
- Network access to `gulf.moneroocean.stream:10128`
- Optional: `Ctrl+C` to stop the loop

No external packages are required.

## Installation

```bash
git clone https://github.com/kozmonot20/mono.git
cd mono
python3 monero.py
```

A virtual environment is optional:

```bash
python3 -m venv .venv
source .venv/bin/activate
python monero.py
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
python monero.py
```

## Configuration

The repository contains a hard-coded wallet string and pool settings in `monero.py`:

```python
MONERO_CUZDAN = "..."
POOL_ADRESI = "gulf.moneroocean.stream"
POOL_PORT = 10128
MINER_NAME = "Kozmo_Saf_Python_V3"
```

Because the script is not a working mining implementation, changing these values will not cause it to mine Monero or submit valid shares.

## Running

```bash
python3 monero.py
```

The script attempts a TCP connection, sends a JSON login request, and then starts the local synthetic nonce loop. Stop it with `Ctrl+C`.

## Important Limitation

Do not represent the script's output as actual Monero mining. It has no connection to wallet accounting or Monero/XMR block production. Use an actual maintained Monero miner and official pool documentation for real mining.

## Hardware and Legal Disclaimer

Even a synthetic loop can consume CPU and generate heat. Stop the script on any overheating or instability. Real mining may increase power and cooling costs and can damage poorly cooled devices. Use only approved pools and wallets, and only on devices and networks you own or are authorized to use.

Cryptocurrency activity may be regulated or prohibited in some locations. Mining income is uncertain and may be less than hardware and electricity costs. The author and contributors provide no guarantee of profit or safe operation.
