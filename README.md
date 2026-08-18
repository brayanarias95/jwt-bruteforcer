# JWT Bruteforcer

A Python script designed to crack JSON Web Token (JWT) secrets using a dictionary attack (brute force). It supports both sequential and multithreaded (parallel) execution to speed up the cracking process.

## Features

- **Brute Force Attack:** Attempts to decode a JWT using a provided wordlist.
- **Parallel Execution:** Optionally run the attack using multiple threads for significantly faster cracking.
- **Custom Wordlists:** Specify your own wordlist (defaults to `rockyou.txt`).
- **Supports Multiple Algorithms:** Automatically checks against common algorithms like HS256, HS384, and HS512.

## Requirements

The script requires Python 3 and the `PyJWT` library.

Install the required dependency:

```bash
pip install PyJWT
```

## Usage

```bash
python jwt-bruteforcer.py <jwt_token> [options]
```

### Positional Arguments
- `jwt_token`: The JWT token you want to crack (ensure it is wrapped in quotes).

### Optional Arguments
- `-h`, `--help`: Show the help message and exit.
- `-w WORDLIST`, `--wordlist WORDLIST`: Path to the wordlist file. (Default: `rockyou.txt`)
- `-p`, `--paralelo`: Enable parallel brute forcing for faster execution.
- `-t THREADS`, `--threads THREADS`: Number of threads to use in parallel mode. (Default: `4`)

## Examples

**Sequential attack using the default `rockyou.txt` wordlist:**
```bash
python jwt-bruteforcer.py "eyJhbGciOiJIUzI1NiIsInR5cCI..."
```

**Sequential attack using a custom wordlist:**
```bash
python jwt-bruteforcer.py "eyJhbGciOiJIUzI1NiIsInR5cCI..." -w /path/to/custom_wordlist.txt
```

**Parallel attack using 8 threads:**
```bash
python jwt-bruteforcer.py "eyJhbGciOiJIUzI1NiIsInR5cCI..." -p -t 8
```

## Disclaimer

This tool is for educational purposes and authorized penetration testing only. Do not use this script against systems or applications you do not have permission to test.
