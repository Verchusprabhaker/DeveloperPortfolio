# DeveloperPortfolio

A Beginner Developer Ecosystem Portfolio built for the CSE103 capstone at K.R. Mangalam University, Gurugram. It collects the work from my first semester: Linux, shell scripting, Git and APIs, and my professional profiles.

**Author:** Verchus Prabhaker | B.Tech CSE (AI & ML), batch of 2029

- GitHub: https://github.com/Verchusprabhaker
- LinkedIn: https://www.linkedin.com/in/verchus-prabhaker-a86a39396
- Live site: https://verchusprabhaker.github.io/DeveloperPortfolio

## Repository Structure

| Folder | What it contains |
|--------|------------------|
| `Linux/` | `system_profile.md` (hardware table and binary conversion) and `commands_output.txt` |
| `ShellScripts/` | `sysinfo.sh` (system report) and `backup.sh` (folder backup), with sample output |
| `API/` | GitHub and JSONPlaceholder API responses, a Python fetch script and `api_summary.md` |
| `Portfolio/` | `resume.pdf` and `learning_roadmap.md` |
| `Screenshots/` | Supporting screenshots for all sections |

## Sections

### 1. Linux and system documentation
Documents my MacBook's hardware (CPU, RAM, storage, OS and kernel) using terminal commands, plus a worked binary conversion.

### 2. Shell scripting
`sysinfo.sh` prints a formatted system report. `backup.sh <folder>` creates a timestamped `.tar.gz` backup and logs the result.

![Backup demo](Screenshots/backup_demo.png)

### 3. GitHub and API interaction
Fetches my GitHub profile and sample posts with `curl` and Python, and filters the JSON with `jq`.

### 4. Portfolio and career roadmap
My one-page resume and a semester-wise learning roadmap.

## How to Run the Scripts

```bash
chmod +x ShellScripts/*.sh
./ShellScripts/sysinfo.sh
./ShellScripts/backup.sh ~/DeveloperPortfolio
```
