# Memory Analysis — Forensics Carving Script

My second course project: a Bash script that takes a memory dump or disk image file and carves it for useful forensic artifacts, then packages the findings.

## What it does

- Requires root and validates that the file you point it at exists
- Checks the file can be handled by Volatility (`vol`)
- Installs the carving tools if they are missing: `bulk-extractor`, `binwalk`, `foremost`, and `strings`
- Carves the file for embedded content — including PCAP files, executables, passwords, and email addresses if they are present in the memory image
- Collects results into a `Forensics` folder, reports how many files were found, exports a report to your current directory, and zips the results

## How to run

```bash
chmod +x 2st.sh
sudo ./2st.sh
```

Enter the full path to the memory dump or image file when prompted.

## Requirements

- Linux with Bash and root/sudo
- Volatility (`vol`), `bulk-extractor`, `binwalk`, `foremost`, `strings` (the script installs what it can)

## Notes

An early learning project — not polished, but it taught me how memory forensics tooling fits together. Feel free to use and adapt it.
