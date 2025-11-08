# Home Directory Structure Overview

## Current Status: ✅ Structure Prepared

The directory structure has been created and is ready for:
1. Adding new repositories
2. Migrating existing directories (when ready)

## Directory Tree

```
/home/quant/
├── repos/                    # ✅ Created - Source code repositories
│   ├── core/                # Core QuantConnect/Lean ecosystem
│   ├── infrastructure/      # Infrastructure repos (optional)
│   ├── strategies/         # Trading strategies & research
│   ├── operations/         # Operations automation
│   └── dashboards/          # Visualization & UIs
│
├── data/                    # ✅ Created - Runtime data & artifacts
│   ├── mlflow/             # MLflow tracking data (empty, ready)
│   ├── prefect/             # Prefect state (empty, ready)
│   ├── qc-data/             # QuantConnect data cache (empty, ready)
│   └── mlruns/              # Legacy MLflow runs (empty, ready)
│
├── processes/               # ✅ Created - Executable flows
│   └── (prefect_processes will be moved here)
│
├── environments/            # ✅ Created - Python virtual environments
│   └── (quant_env, mlflow-venv will be moved here)
│
└── infrastructure/          # ✅ Created - Infrastructure configs
    └── (prefect-docker, logs will be moved here)
```

## What's Ready

✅ All directory structure created
✅ Proper permissions set (quant:quant)
✅ README files in each directory
✅ Migration plan documented
✅ Quick reference guide for adding repos

## What's Next

1. **Add New Repos**: Clone repos into `/home/quant/repos/{category}/`
2. **Review Migration Plan**: See `/home/quant/MIGRATION-PLAN.md`
3. **Execute Migration**: Move existing directories when ready
4. **Update Configs**: Update systemd, Docker, Python paths after migration

## Important Notes

- **No changes made yet** - Existing directories remain in place
- **Structure is ready** - You can start cloning new repos immediately
- **Migration is optional** - Can be done later when convenient
- **Prefect/MLflow/Streamlit** - Do NOT clone source repos (using installed packages)

## Quick Commands

```bash
# View structure
tree -L 2 /home/quant/{repos,data,processes,environments,infrastructure}

# Check permissions
ls -la /home/quant/ | grep -E "repos|data|processes|environments|infrastructure"

# Read migration plan
cat /home/quant/MIGRATION-PLAN.md
```

