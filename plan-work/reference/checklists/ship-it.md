# Ship it checklist (paste filled; run audit before creating issues)

- [ ] Presented plan to human; got approval to open issues
- [ ] Read `reference/shipping.md` and `reference/issue-meta.md`
- [ ] Epic + native sub-issues (no body checklist hierarchy)
- [ ] Titles `[WBS id] …`; Depends on + Blocked by; no assignees; no Start/End; no workflow labels
- [ ] Integration branch name on epic
- [ ] Ran `scripts/wbs-audit audit-plan <epic#>` and it exited 0
- [ ] Post-create audit in shipping.md pass (fail-closed)
- [ ] STOP: wrote no implementation code
