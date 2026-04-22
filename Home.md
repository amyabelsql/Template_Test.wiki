# SQL_BITS_2026 Wiki

Welcome to the **GitHub as a Creative Playground for Database Professionals** wiki!

*Presented by Amy Abel & Rob Volk*

---

## About This Repository

This repository serves as a companion to our SQL Bits 2026 session. It demonstrates how database professionals can leverage GitHub far beyond basic version control --- transforming it into a powerful automation and collaboration platform.

---

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Getting Started](#getting-started) | Clone, setup, and run your first demo |
| [Demo Modules](#demo-modules) | All 8 demo sections with direct links |
| [Prerequisites](#prerequisites) | What you need before starting |
| [Troubleshooting](#troubleshooting) | Common issues and solutions |

---

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/SQL_BITS_2026.git
cd SQL_BITS_2026
```

### 2. Enable Git Hooks
```bash
bash setup-hooks.sh
```

### 3. Start SQL Server (Docker Required)
```bash
bash Automated_Query_Plan_Analysis/run_analysis.sh
```

> **Tip:** Follow the full demo script at [`Instructions/00_MASTER_DEMO_SCRIPT.md`](../Instructions/00_MASTER_DEMO_SCRIPT.md)

---

## Demo Modules

### Part 1: Quick Wins
| Demo | Description | Folder |
|------|-------------|--------|
| **Browser Shortcuts** | Press `.` for instant IDE, `t` for file finder | `Shortcuts/` |
| **GitHub CLI** | Work with PRs/Issues from terminal | `GitHub_CLI/` |

### Part 2: Templates & Standards
| Demo | Description | Folder |
|------|-------------|--------|
| **PR Templates** | Consistent pull request format | `Templates/` |
| **Issue Templates** | Structured bug reports & feature requests | `Templates/` |
| **SQL Templates** | Stored proc, table, migration boilerplate | `Templates/` |
| **Preflight Checklist** | Deployment verification steps | `Preflight_Checklist/` |

### Part 3: Local Automation (Git Hooks)
| Demo | Description | Folder |
|------|-------------|--------|
| **Pre-Commit Hook** | Block `SELECT *`, credentials in code | `Commit_Hooks/` |
| **Commit-Msg Hook** | Enforce commit message format | `Commit_Hooks/` |
| **Post-Commit Hook** | Auto-generate audit log | `Commit_Hooks/` |

### Part 4: Server Automation (GitHub Actions)
| Demo | Description | Folder |
|------|-------------|--------|
| **Risk Check** | Auto-label dangerous PRs | `.github/workflows/` |
| **Scheduled Jobs** | Daily health checks, weekly reports | `GitHub_Actions_Scheduled/` |

### Part 5: Access Control
| Demo | Description | Folder |
|------|-------------|--------|
| **CODEOWNERS** | Auto-assign reviewers by file type | `CODEOWNERS/` |
| **Branch Protection** | Require reviews, block force push | `Branch_Protection/` |

### Part 6: Advanced Git
| Demo | Description | Folder |
|------|-------------|--------|
| **Git Bisect** | Binary search to find regressions | `Git_Bisect/` |

### Part 7: Team Collaboration
| Demo | Description | Folder |
|------|-------------|--------|
| **Saved Replies** | Pre-written review comments | `Saved_Replies/` |
| **Discussions** | Searchable team knowledge base | `Discussions_Knowledge_Base/` |
| **Projects** | Visual release tracking | `GitHub_Projects/` |
| **Gists** | Personal SQL snippet library | `Gists/` |

### Part 8: Live SQL Automation
| Demo | Description | Folder |
|------|-------------|--------|
| **Query Plan Analysis** | Detect performance regressions | `Automated_Query_Plan_Analysis/` |
| **Health Checks** | Find problems before users do | `Health_Checks/` |
| **Schema Drift** | Detect unauthorized schema changes | `Schema_Compare/` |

---

## Prerequisites

- **Git** (v2.30+)
- **GitHub CLI** (`gh`) --- [Install Guide](https://cli.github.com/)
- **Docker** --- Required for SQL Server demos
- **SQL Server** --- Container provided, or use your own instance
- **Bash** --- For running automation scripts

---

## Troubleshooting

### Git hooks not running?
Ensure you ran `bash setup-hooks.sh` after cloning.

### Docker container won't start?
Check Docker Desktop is running and you have sufficient memory allocated (minimum 2GB for SQL Server).

### GitHub CLI not authenticated?
Run `gh auth login` and follow the prompts.

### Permission denied on scripts?
Make scripts executable:
```bash
chmod +x *.sh
```

---

## Additional Resources

- [Git Cheat Sheet](../01_GitCheatSheet.md) --- Quick reference for common Git commands
- [GitHub CLI Aliases](../GitHub_CLI/gh_aliases.sh) --- Productivity shortcuts for `gh`
- [Master Demo Script](../Instructions/00_MASTER_DEMO_SCRIPT.md) --- Step-by-step walkthrough

---

## Session Abstract

> GitHub often gets pigeonholed as a tool strictly for software developers or a basic storage locker for SQL scripts. If you are a database professional who only uses it for version control, you are leaving a massive amount of functionality on the table.
>
> In this session, we challenge that mindset by demonstrating how to turn GitHub into a creative playground for the data professional.

---

## Contact

- **Amy Abel** --- [GitHub Profile](#)
- **Rob Volk** --- [GitHub Profile](#)

---

*Last updated: April 2026*
