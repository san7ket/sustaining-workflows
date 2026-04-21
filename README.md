# Sustaining Workflows

Workflow definitions for RHOAI sustaining engineering on the Ambient Code Platform (ACP).

## Available Workflows

| Workflow | Description |
|----------|-------------|
| [cve-triage-fix](workflows/cve-triage-fix/) | Triage and fix CVE vulnerabilities across RHOAI components |

## Usage

### In ACP

Select "CVE Triage &amp; Fix" from the workflow picker, or use Custom Workflow:

| Field | Value |
|-------|-------|
| URL | `https://github.com/YOUR-ORG/sustaining-workflows.git` |
| Branch | `main` |
| Path | `workflows/cve-triage-fix` |

### Adding Workflows

See [AGENTS.md](AGENTS.md) for guidelines on creating and modifying workflows.
