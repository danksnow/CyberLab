# Evidence

Raw case files: PCAPs, memory dumps, disk images, emails, logs, samples.

**Everything in this folder except this README is git-ignored.** Never push evidence or malware to GitHub.

- One subfolder per case, matching `Cases/` names (e.g. `Evidence/04-Ransomware-Forensics/`)
- Record a SHA256 for each file in that case's README
- Keep malware samples in password-protected zips (password `infected`) and only open them in an isolated VM
