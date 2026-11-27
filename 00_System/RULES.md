# Multi-Agent Vault Rules
1. **Read Order:** Always read `00_System/STATE.md` first. Only read the specific file listed in `Target File`. Never scan the entire vault.
2. **Append-Only:** Never overwrite or delete existing `.md` files in `01_`, `02_`, or `03_` folders. Create new files using `YYYY-MM-DD_stage_topic.md`.
3. **Handoff Update:** Upon finishing your task, update `Active Stage`, `Target File`, and append a 1-line timestamped log in `00_System/STATE.md`.
