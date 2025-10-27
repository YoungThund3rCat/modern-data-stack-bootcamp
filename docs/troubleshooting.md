# Troubleshooting Guide

Common issues and their solutions for the Modern Data Stack Bootcamp.

## Table of Contents

1. [dbt Issues](#dbt-issues)
2. [DuckDB Issues](#duckdb-issues)
3. [Great Expectations Issues](#great-expectations-issues)
4. [Jupyter Notebook Issues](#jupyter-notebook-issues)
5. [Git Issues](#git-issues)

## dbt Issues

### dbt: command not found

**Symptoms:**
```bash
zsh: command not found: dbt
```

**Solutions:**
1. Activate your virtual environment: `source venv/bin/activate`
2. Install dbt: `pip install dbt-core dbt-duckdb`
3. Verify installation: `which dbt` (should show path to dbt)

### Profile Not Found

**Symptoms:**
```
Could not find profile 'bootcamp'
```

**Solutions:**
1. Check profiles file exists: `ls ~/.dbt/profiles.yml`
2. Verify the profile name matches: `cat ~/.dbt/profiles.yml`
3. Copy example profile: `cp profiles.yml.example ~/.dbt/profiles.yml`

### Database Connection Failed

**Symptoms:**
```
Catalog Error: Failed to initialize
```

**Solutions:**
1. Verify DuckDB path in `profiles.yml` is correct
2. Ensure file exists at that path: `ls /path/to/file`
3. Check file permissions: `chmod 644 /path/to/file`

## DuckDB Issues

### SQLite Extension Not Loading

**Symptoms:**
```
Extension sqlite_scanner not found
```

**Solutions:**
1. Update DuckDB: `pip install --upgrade duckdb`
2. Verify extension: `PRAGMA extension_list;` in DuckDB

### Database Lock Error

**Symptoms:**
```
Database is locked
```

**Solutions:**
1. Close other connections to the database
2. Check for hanging processes: `ps aux | grep duckdb`
3. Restart your terminal/session

## Great Expectations Issues

### Import Error

**Symptoms:**
```
ImportError: cannot import name 'great_expectations'
```

**Solutions:**
1. Install GE: `pip install great-expectations`
2. Verify version: `pip show great-expectations`
3. Restart kernel/terminal

### Context Not Initialized

**Symptoms:**
```
Context not initialized
```

**Solutions:**
1. Run `great_expectations init` in project directory
2. Check for `great_expectations.yml` file
3. Verify file structure exists

## Jupyter Notebook Issues

### Kernel Not Found

**Symptoms:**
```
No kernel found for notebook
```

**Solutions:**
1. Install ipykernel: `pip install ipykernel`
2. Register kernel: `python -m ipykernel install --user --name bootcamp`
3. Select kernel in Jupyter: Kernel → Change Kernel

### Module Not Found in Notebook

**Symptoms:**
```
ModuleNotFoundError: No module named 'pandas'
```

**Solutions:**
1. Install module: `pip install pandas`
2. Restart notebook kernel
3. Check virtual environment is activated

## Git Issues

### Git Repository Not Found

**Symptoms:**
```
fatal: not a git repository
```

**Solutions:**
1. Initialize git: `git init`
2. Add remote: `git remote add origin <url>`
3. Check status: `git status`

### Push Rejected

**Symptoms:**
```
! [rejected] main -> main (fetch first)
```

**Solutions:**
1. Pull latest changes: `git pull origin main`
2. Resolve conflicts if any
3. Push again: `git push origin main`

## General Tips

### Restart Everything

If all else fails:
1. Deactivate and reactivate virtual environment
2. Restart your IDE/terminal
3. Clear dbt cache: `dbt clean`
4. Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`

### Check Versions

Verify all versions:
```bash
python --version
dbt --version
pip list
```

### Get Detailed Error Info

For more verbose error messages:
```bash
dbt debug --verbose
```

## Still Having Issues?

1. Check the [Setup Guide](setup.md) for detailed instructions
2. Review logs in the `logs/` directory
3. Search course discussion forum for your specific error
4. Ask in the course Q&A channel with:
   - Your error message
   - Your Python version
   - Your operating system
   - Steps you've already tried

