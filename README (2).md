# Student Developer Toolkit — CS Fundamentals Capstone

**Prepared by:** Manya Sarkar  
**Programme:** BCA — Artificial Intelligence and Data Science  
**Institution:** K.R. Mangalam University  

## Project overview
This project brings together introductory computer-science skills in one repository: Linux command-line practice, Bash automation, REST API requests, JSON processing, Git documentation, and a responsive personal portfolio website.

## Learning objectives
- Navigate a Linux environment and inspect files and system resources.
- Write Bash scripts for system reporting and timestamped backups.
- Retrieve public data from REST APIs using `curl`.
- Inspect and filter JSON using `jq`.
- Organize project files and track changes with Git.
- Present learning goals and project work in an HTML/CSS portfolio.

## Repository layout
```text
Manya_CS_Fundamentals_Capstone/
├── API/
│   ├── fetch_github_profile.sh
│   ├── fetch_sample_posts.sh
│   └── api_workflow.md
├── Linux/
│   ├── command_practice.md
│   └── system_profile_template.md
├── Portfolio/
│   └── learning_roadmap.md
├── Screenshots/
│   └── evidence_checklist.md
├── ShellScripts/
│   ├── backup.sh
│   └── sysinfo.sh
├── index.html
└── README.md
```

## Requirements
- Linux or Ubuntu on WSL2
- Bash, `curl`, `jq`, `tar`, and Git
- A web browser for `index.html`

## Run the scripts
Make scripts executable: `chmod +x ShellScripts/*.sh API/*.sh`

Generate a system report: `./ShellScripts/sysinfo.sh`

Back up this project: `./ShellScripts/backup.sh .`

Fetch GitHub profile data: `./API/fetch_github_profile.sh sarkarmanya2008-lang`

Fetch sample posts: `./API/fetch_sample_posts.sh`

The API scripts need an internet connection. They create their JSON output files when run. System output is generated from the computer on which the script runs; no sample hardware values are presented as Manya's device information.

## Portfolio links
- GitHub: https://github.com/sarkarmanya2008-lang
- LinkedIn: https://www.linkedin.com/in/manya-sarkar-128632432

## Evidence and submission note
Run the scripts on your own system, review the output, and add your own screenshots to `Screenshots/`. Confirm the course's required submission format and add any required student/roll-number details before submitting.
