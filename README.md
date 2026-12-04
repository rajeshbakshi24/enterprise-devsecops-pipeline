# Enterprise DevSecOps Pipeline

Build a sample HTTP service, run validation, scan the container and document promotion requirements.

Independent reference implementation for a cloud and DevOps portfolio. Uses synthetic resources and sample data only; not employer code.

## Architecture

```mermaid
flowchart LR
  G[Git] --> T[Test] --> B[Build] --> S[Trivy] --> A[Approval and digest promotion]
```

## Quick start

```bash
docker build -t rbcloudops-demo:local .
docker run --rm -p 127.0.0.1:8080:8080 rbcloudops-demo:local
```

## Validate

```bash
python -m unittest discover -s tests -v
```

## Engineering decisions

- Keep configuration external and credentials out of Git.
- Validate changes before applying them; prefer reversible operations.
- Log outcomes and record evidence before claiming reliability or cost improvements.

The Jenkins pipeline fails closed on high/critical findings. No public image push or deployment is performed.

## Scope

This is a reference lab, not a certified production deployment. Check cloud charges and security requirements before deploying. See [security guidance](SECURITY.md).

[RB CloudOps Academy](https://rajeshbakshi-cloud-devops.vercel.app/)
