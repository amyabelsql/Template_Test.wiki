# CODEOWNERS - Auto-Assign SQL Reviewers

Route code reviews automatically based on what files are changed.

---

## Demo Steps (Copy & Paste)

### Step 1: Create the CODEOWNERS file
```bash
mkdir -p /Users/amyabel/IdeaProjects/SQL_BITS_2026/.github
cp /Users/amyabel/IdeaProjects/SQL_BITS_2026/CODEOWNERS/CODEOWNERS_Example /Users/amyabel/IdeaProjects/SQL_BITS_2026/.github/CODEOWNERS
```

### Step 2: Commit and push
```bash
git add .github/CODEOWNERS
git commit -m "[docs] Add CODEOWNERS for automatic review routing"
git push
```

### Step 3: Test it
1. Create a branch and modify a `.sql` file
2. Open a Pull Request
3. Watch the reviewers get auto-assigned

---

## What It Does

| File/Folder Pattern | Auto-Assigned Reviewer |
|---------------------|------------------------|
| `*.sql` | @sql-reviewers |
| `/Database/Procedures/` | @dba-team |
| `/Database/Security/` | @security-team |
| `/Migrations/` | @dba-team @app-team |
| `/Database/Tables/` | @schema-owners |

---

## Real-World Scenarios

1. **Security changes always get security review** - Any file in `/Security/` pings the security team
2. **Schema changes need DBA approval** - Table modifications require DBA sign-off
3. **Migrations need both teams** - App team and DBA team must both approve
4. **All SQL gets baseline review** - Every `.sql` file gets at least one SQL-savvy reviewer

---

## CODEOWNERS Syntax

```
# Basic syntax: pattern   @owner

# Specific file
/Database/critical_table.sql   @senior-dba

# Folder (recursive)
/Database/Procedures/   @dba-team

# File extension (anywhere in repo)
*.sql   @sql-reviewers

# Multiple owners (all get notified, any can approve)
/Migrations/   @dba-team @app-team

# Teams (requires GitHub org)
*.sql   @myorg/database-team
```

---

## Files

| File | Purpose |
|------|---------|
| `00_README.md` | This overview |
| `CODEOWNERS_Example` | Ready-to-use CODEOWNERS file |

---

## Pro Tips

### Order Matters
Later rules override earlier ones. Put general rules first, specific rules last:

```
# General rule (applies to all SQL)
*.sql   @sql-reviewers

# Specific override (security SQL gets special treatment)
/Database/Security/*.sql   @security-team
```

### Require CODEOWNERS Approval
Enable in repo Settings > Branches > Branch protection:
- [x] Require review from Code Owners

This means PRs cannot merge until the designated owner approves.

---

## Common Patterns for Database Teams

```
# All SQL files need review
*.sql                           @sql-reviewers

# Schema changes are high-risk
/Database/Tables/               @dba-lead @schema-owners
/Database/Constraints/          @dba-lead

# Stored procedures - standard review
/Database/Procedures/           @dba-team
/Database/Functions/            @dba-team

# Security is critical
/Database/Security/             @security-team @dba-lead
/Database/Users/                @security-team
/Database/Roles/                @security-team

# Migrations need multiple eyes
/Migrations/                    @dba-team @app-lead

# ETL/Data changes
/ETL/                           @data-team @dba-team

# Documentation - anyone can review
/docs/                          @team-lead
*.md                            @team-lead
```
