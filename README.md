
# ARVec — OpenARVec 1.0 Standard + ARVec-SIM Encoder

This repository contains:
- **OpenARVec 1.0** (open, portable specification for adaptive‑resolution embeddings)
- **ARVec-SIM encoder** (deterministic reference implementation)

## What is OpenARVec?
OpenARVec is an open standard to represent imagery as **scale-conditioned vector embeddings**, independent of any vendor or framework.

- Spec: [`SPECIFICATION.md`](./SPECIFICATION.md)
- Reference encoder (deterministic): [`arvec-sim/`](./arvec-sim)

## Quickstart (Encoder)
```bash
cd arvec-sim
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -U pip && pip install -r requirements.txt
python examples/demo_poc.py
```

## Publish to GitHub (Windows one-click)
From PowerShell in the same folder as `publish_to_github.ps1`:
```powershell
powershell -ExecutionPolicy Bypass -File publish_to_github.ps1
```
This script creates a folder named `ARVec`, copies the repo files into it, and pushes to
`https://github.com/seantucker-spais/ARVec.git`.

## License
- Spec text: CC-BY 4.0
- Code: MIT
