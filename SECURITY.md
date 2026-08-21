# Safety notice
This repository is a forensic reference about incident INC-2026-07-28-01.
The payload files under `evidence/` are **defanged** (the command-and-control
host `10.100.0.235` is replaced with an invalid placeholder) and are provided
for static inspection only. **Do not run any file in this repository.** The
`postinstall` behaviour of the original dropper fires on `npm install`.
