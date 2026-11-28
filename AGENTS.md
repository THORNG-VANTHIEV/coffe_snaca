# SNACA customer UI agent workflow

The primary agent is the **coordinator** for code or menu changes. It assigns scoped implementation to a **developer** agent and sends each completed task or feature to a separate **reviewer** agent. The developer fixes review findings, and the reviewer checks the fix before the coordinator reports completion.

Agents may exchange requirements, relevant data, changed files, diffs, test results, and review findings through agent messages and the shared workspace. Do not share tokens, passwords, `.env` contents, or unrelated personal data. All agents inherit the parent session's permissions and must follow the user's instructions.

For implementation, the developer reports changed files, checks run, and remaining risks. The reviewer reports actionable findings with file and line references, or explicitly states what passed review. The coordinator handles final integration and user communication.

The customer UI is deployed from two repositories with different base URLs. Preserve each site's URL configuration when pushing. Menu product data comes from the Laravel admin; use its publish workflow for menu changes.

Run `npm run check` for affected behavior and `npm run build` when a change affects the deployable site.
