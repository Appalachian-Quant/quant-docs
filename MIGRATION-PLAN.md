# Home Directory Reorganization - Migration Plan

## Overview

This document outlines the migration plan to reorganize `/home/quant` into a structured, scalable layout.

## Target Structure (Option 1: Category-Based)

```
/home/quant/
├── repos/              # All source code repositories
├── data/               # Runtime data & artifacts
├── processes/          # Executable flows/scripts
├── environments/       # Python virtual environments
└── infrastructure/     # Infrastructure configs & logs
```

## Current → Target Mapping

### Repositories (repos/)

| Current | Target | Status |
|--------|--------|--------|
| `lean_org/` | `repos/core/Lean/` | ⏳ Pending |
| `streamlit/` | `repos/dashboards/streamlit/` | ⏳ Pending |
| `streamlit-backtest-dashboard/` | `repos/dashboards/streamlit-backtest-dashboard/` | ⏳ Pending |

**New Repos to Add:**
- `repos/core/client-python/` - QuantConnect Python client
- `repos/core/data-connectors/` - Data connectors
- `repos/strategies/quant-strategies/` - Production strategies
- `repos/strategies/quant-research/` - Research code
- `repos/strategies/pybroker/` - PyBroker strategies
- `repos/operations/quant-ops/` - Operations automation

### Data (data/)

| Current | Target | Status |
|--------|--------|--------|
| `mlflow/` | `data/mlflow/` | ⏳ Pending |
| `prefect_home/` | `data/prefect/` | ⏳ Pending |
| `qc-data/` | `data/qc-data/` | ⏳ Pending |
| `mlruns/` | `data/mlruns/` | ⏳ Pending |

### Processes (processes/)

| Current | Target | Status |
|--------|--------|--------|
| `prefect_processes/` | `processes/prefect_processes/` | ⏳ Pending |

### Environments (environments/)

| Current | Target | Status |
|--------|--------|--------|
| `quant_env/` | `environments/quant_env/` | ⏳ Pending |
| `mlflow-venv/` | `environments/mlflow-venv/` | ⏳ Pending |

### Infrastructure (infrastructure/)

| Current | Target | Status |
|--------|--------|--------|
| `infra/prefect-docker/` | `infrastructure/prefect-docker/` | ⏳ Pending |
| `prefect_logs/` | `infrastructure/logs/` | ⏳ Pending |

## Migration Steps

### Phase 1: Create Structure ✅
- [x] Create directory structure
- [x] Set proper permissions
- [x] Create README documentation

### Phase 2: Stop Services (Before Migration)
```bash
# Stop Prefect Server
sudo systemctl stop prefect-server-host.service

# Stop Prefect Agent
sudo systemctl stop prefect-agent-qc-host.service

# Stop any other services using these directories
```

### Phase 3: Move Directories
```bash
# Repositories
mv /home/quant/lean_org /home/quant/repos/core/Lean
mv /home/quant/streamlit /home/quant/repos/dashboards/streamlit
mv /home/quant/streamlit-backtest-dashboard /home/quant/repos/dashboards/streamlit-backtest-dashboard

# Data
mv /home/quant/mlflow /home/quant/data/mlflow
mv /home/quant/prefect_home /home/quant/data/prefect
mv /home/quant/qc-data /home/quant/data/qc-data
mv /home/quant/mlruns /home/quant/data/mlruns

# Processes
mv /home/quant/prefect_processes /home/quant/processes/prefect_processes

# Environments
mv /home/quant/quant_env /home/quant/environments/quant_env
mv /home/quant/mlflow-venv /home/quant/environments/mlflow-venv

# Infrastructure
mv /home/quant/infra /home/quant/infrastructure
mv /home/quant/prefect_logs /home/quant/infrastructure/logs
```

### Phase 4: Update Configuration Files

**Systemd Services:**
- Update `prefect-server-host.service`: `WorkingDirectory`, `PREFECT_HOME`
- Update `prefect-agent-qc-host.service`: `WorkingDirectory`, `PYTHONPATH`

**Docker Compose (if used):**
- Update volume mount paths
- Update `PREFECT_HOME` environment variable

**Python Scripts:**
- Update `PYTHONPATH` references
- Update import paths if needed

**Prefect Flows:**
- Update paths in `quantconnect_mlflow_orchestrator_local.py`
- Update MLflow artifact paths
- Update QuantConnect project paths

### Phase 5: Restart Services
```bash
# Restart Prefect Server
sudo systemctl start prefect-server-host.service

# Restart Prefect Agent
sudo systemctl start prefect-agent-qc-host.service

# Verify services
sudo systemctl status prefect-server-host.service
sudo systemctl status prefect-agent-qc-host.service
```

### Phase 6: Validate
- [ ] Prefect Server starts successfully
- [ ] Prefect Agent connects to server
- [ ] Test flow run executes successfully
- [ ] MLflow artifacts written to new location
- [ ] All paths resolve correctly

## Rollback Plan

If migration fails, symlinks can be used temporarily:

```bash
# Create symlinks at old locations pointing to new locations
ln -s /home/quant/repos/core/Lean /home/quant/lean_org
ln -s /home/quant/data/mlflow /home/quant/mlflow
# ... etc
```

## Notes

- **Do NOT migrate yet** - Structure is prepared, awaiting your approval
- All existing directories remain in place until migration
- New repos should be cloned directly into target locations
- Test migration with one directory first before full migration

## Next Steps

1. ✅ Directory structure created
2. ⏳ Review and approve migration plan
3. ⏳ Clone new repositories into target locations
4. ⏳ Execute migration (when ready)
5. ⏳ Update all configuration files
6. ⏳ Validate and test

