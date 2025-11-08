# Cursor Rules Summary & Recommendations

## 📋 Overview

I've created a comprehensive `.cursorrules` file at `/home/quant/.cursorrules` that covers your entire infrastructure stack. This document summarizes what's included and provides recommendations for updating your existing rules.

## ✅ What's Included in `.cursorrules`

### 1. **Infrastructure & System Management**
- Complete directory structure conventions
- Systemd service management rules
- Path conventions and environment variables
- Service startup order and dependencies

### 2. **Prefect Orchestration**
- Flow development patterns
- Agent configuration
- Deployment best practices
- Artifact path handling

### 3. **MLflow Experiment Tracking**
- Configuration standards
- Artifact handling (HTTP vs file URIs)
- Experiment structure
- Database and artifact locations

### 4. **Streamlit Dashboards**
- Docker Compose configuration
- Environment variables
- Artifact and data root paths

### 5. **QuantConnect Lean Integration**
- CLI configuration
- Project structure
- Command resolution patterns
- Data source preferences (Massive vs Cloud)

### 6. **Repository Organization**
- Category-based structure
- Dependency management
- Git workflow (SSH)

### 7. **Data Management**
- Directory structure
- Blobfuse2 mount handling
- Permission requirements

### 8. **Development Workflow**
- Code change process
- Testing checklist
- Error handling patterns

### 9. **Security & Permissions**
- SSH key management
- Service user permissions
- File ownership rules

### 10. **Integration with Existing Quant Rules**
- References to your existing QuantConnect Lean rules
- Code quality standards
- Framework patterns

### 11. **Troubleshooting Commands**
- Service status checks
- Path verification
- Artifact verification
- Prefect API checks

### 12. **Migration & Rollback**
- Migration safety rules
- Rollback procedures

## 🔧 Recommendations for Your Existing Rules

### **1. Update "Senior Quant" Rules**

**Current Focus**: QuantConnect Lean Python development only

**Suggested Additions**:

```markdown
## Infrastructure Context
- **Prefect Orchestration**: Flows in `/home/quant/processes/prefect_processes/`
- **MLflow Tracking**: Server at `http://localhost:5000`, artifacts at `/mnt/mlflow-artifacts`
- **Execution**: Prefect Agent executes flows, not direct Lean CLI
- **Artifacts**: Must log to MLflow after backtest completion

## Path Conventions
- **Projects**: Located in `/home/quant/repos/strategies/{repo-name}/`
- **Data**: Use `/home/quant/data/qc-data/{project}/{backtest_id}/`
- **Environments**: Use `/home/quant/environments/quant_env/bin/python`
- **Never** hardcode paths - use environment variables

## Prefect Integration
- **Flow Structure**: Use `@task` and `@flow` decorators
- **Logging**: Use `get_run_logger()` for Prefect logs
- **Artifacts**: Return paths for MLflow logging
- **Environment**: Pass `lean_cmd` path between tasks
```

### **2. Update "Implementation Engineer" Rules**

**Current Focus**: Code implementation only

**Suggested Additions**:

```markdown
## Infrastructure Requirements
- **Service Dependencies**: Code must work with systemd services
- **Path Resolution**: Use environment variables, not hardcoded paths
- **Artifact Paths**: Check `MLFLOW_TRACKING_URI` scheme (http vs file)
- **Permission Handling**: All files must be `quant:quant` owned

## Prefect Flow Patterns
- **Task Dependencies**: Return values for downstream tasks (e.g., `lean_cmd`)
- **Error Handling**: Log to both Prefect UI and file logs
- **Artifact Creation**: Use `MLFLOW_ARTIFACT_ROOT` env var
- **Path Validation**: Verify paths exist before writing

## Service Integration
- **Agent Execution**: Code runs in Prefect Agent context
- **Environment Variables**: Use `PREFECT_API_URL`, `MLFLOW_TRACKING_URI`, etc.
- **Working Directory**: Agent runs from `/home/quant/processes/prefect_processes/`
```

### **3. Update "Backtest & Optimization Lead" Rules**

**Current Focus**: Backtest execution and optimization

**Suggested Additions**:

```markdown
## Execution Context
- **Orchestration**: Backtests run via Prefect flows, not direct Lean CLI
- **Agent Pool**: `quantconnect-backtesting` (limit: 1 concurrent)
- **Storage**: Results stored in `/home/quant/data/qc-data/{project}/{backtest_id}/`
- **Tracking**: All results logged to MLflow automatically

## Lean CLI Integration
- **Command Resolution**: Resolve `lean` command path in `setup_environment` task
- **Path Passing**: Pass resolved path to `launch_backtest` task
- **Execution**: Use `lean cloud backtest` (deprecated) or `lean local` (preferred)
- **Data Source**: Use Massive data for SPY 0DTE (not QuantConnect Cloud)

## MLflow Integration
- **Experiment Name**: Use `MLFLOW_EXPERIMENT_NAME` env var
- **Artifact Location**: Use `MLFLOW_ARTIFACT_ROOT` env var
- **Required Artifacts**: `backtest.json`, `summary_metrics.csv`, `trades.csv`
- **Tracking URI**: `http://localhost:5000` (local server)
```

### **4. Update "Execution Specialist" Rules**

**Current Focus**: Order execution and risk management

**Suggested Additions**:

```markdown
## Infrastructure Context
- **Execution Model**: Runs within Prefect flow tasks
- **Logging**: Use Prefect logger (`get_run_logger()`)
- **Artifact Storage**: Execution logs stored in MLflow artifacts
- **Service Dependencies**: Execution depends on Prefect Agent and MLflow server

## Path Conventions
- **Data Paths**: Use `/home/quant/data/qc-data/` for execution logs
- **Artifact Paths**: Use `/mnt/mlflow-artifacts/` for MLflow artifacts
- **Environment**: Use `/home/quant/environments/quant_env/bin/python`
- **Never** hardcode paths - use environment variables
```

### **5. Update "Research Analyst" Rules**

**Current Focus**: Signal development and research

**Suggested Additions**:

```markdown
## Research Workflow
- **Notebooks**: Store in `/home/quant/repos/strategies/quant-research/`
- **Experiments**: Track in MLflow (`http://localhost:5000`)
- **Artifacts**: Save to `/mnt/mlflow-artifacts/{experiment_name}/`
- **Data**: Use `/home/quant/data/qc-data/` for backtest results

## MLflow Integration
- **Tracking**: Use `mlflow.set_tracking_uri("http://localhost:5000")`
- **Experiments**: Use `MLFLOW_EXPERIMENT_NAME` env var
- **Artifacts**: Use `MLFLOW_ARTIFACT_ROOT` env var
- **Runs**: All research runs logged to MLflow for comparison
```

### **6. Update "Documentation & Delivery Scribe" Rules**

**Current Focus**: Documentation structure

**Suggested Additions**:

```markdown
## Documentation Locations
- **Main Docs**: `/home/quant/docs/`
- **Repo Docs**: `/home/quant/repos/{category}/{repo}/README.md`
- **Migration Docs**: `/home/quant/docs/MIGRATION-*.md`
- **Structure Docs**: `/home/quant/docs/STRUCTURE-*.md`

## Documentation Standards
- **Path References**: Always use absolute paths
- **Service References**: Include systemd service names
- **Environment Variables**: Document all required env vars
- **Troubleshooting**: Include `journalctl` commands for service logs
```

## 🎯 Key Improvements to Consider

### **1. Add Infrastructure Awareness to All Rules**
Every role should know:
- Where code runs (Prefect Agent, systemd services)
- Path conventions (`/home/quant/data/`, `/home/quant/processes/`)
- Environment variables (`MLFLOW_TRACKING_URI`, `PREFECT_API_URL`)
- Service dependencies (MLflow → Prefect Server → Prefect Agent)

### **2. Add Path Resolution Patterns**
All rules should emphasize:
- **Never** hardcode paths
- **Always** use environment variables
- **Always** resolve paths at runtime
- **Always** verify paths exist before use

### **3. Add Service Integration Patterns**
All rules should include:
- How code integrates with systemd services
- How to check service status
- How to view service logs
- How to restart services after changes

### **4. Add Artifact Handling Patterns**
All rules should specify:
- MLflow artifact location resolution
- HTTP vs file URI handling
- Permission checking before writes
- Fallback directory creation

### **5. Add Testing & Validation Patterns**
All rules should include:
- Service startup verification
- Path existence checks
- Permission verification
- End-to-end testing steps

## 📝 Suggested Rule Structure Updates

### **For Each Role, Add:**

```markdown
## Infrastructure Context
- Execution environment (Prefect Agent, systemd, etc.)
- Required services and dependencies
- Path conventions and environment variables
- Service management commands

## Integration Points
- How this role's output integrates with other components
- Required inputs from other roles
- Output formats for downstream consumption

## Validation & Testing
- How to verify this role's work
- Service status checks
- Log verification commands
- End-to-end testing steps
```

## 🔄 Next Steps

1. **Review `.cursorrules`**: Read through `/home/quant/.cursorrules` to understand the full infrastructure context

2. **Update Existing Rules**: Add infrastructure context to each of your existing role-based rules

3. **Test Rules**: Try asking Cursor to perform tasks and verify it follows the new rules

4. **Iterate**: Refine rules based on actual usage patterns

## 📚 Related Documentation

- **Structure Overview**: `/home/quant/docs/STRUCTURE-OVERVIEW.md`
- **Migration Complete**: `/home/quant/docs/MIGRATION-COMPLETE.md`
- **Repository Analysis**: `/home/quant/docs/REPO-ANALYSIS-COMPLETE.md`

## 🎓 Key Takeaways

1. **Infrastructure is First-Class**: All code must work within the Prefect + MLflow + Streamlit stack
2. **Paths are Standardized**: Use the new directory structure consistently
3. **Services are Managed**: Understand systemd service dependencies
4. **Artifacts are Tracked**: Everything goes through MLflow
5. **Testing is Required**: Always verify services and paths after changes

---

**Created**: 2024-11-08
**Last Updated**: 2024-11-08

