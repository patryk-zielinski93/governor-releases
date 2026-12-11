# Changelog

## 0.0.0-preview.8

### Features

- **release:** Select installer target by host (683687e)
- **release:** Add the linux-arm64 target (ad7a8a3)
- **vm:** Add the Apple Silicon vz guest profile (5f54437)
- **vm:** Install host tools via Homebrew on macOS (46fa50a)
- **vm:** Trust a corporate CA in the guest (79aca58)

### Fixes

- **web-e2e:** Restore Storybook lint checks (9822957)
- **server-e2e:** Wait for Run reexecution targets (6090775)
- **dev-env:** Keep the Cockpit login from Homepage (923f29b)
- **dev-env:** Restore Cockpit login at every boot (e353be9)
- **kanban:** Keep the end card visible (9e22f7c)
- **sdk:** Align zod with declaration producer (700b380)
- **release:** Allow slow codex check under QEMU (799489f)
- **release:** Hint --governor-only only locally (0c14d44)
- **release:** Resolve smoke exe under QEMU (6734908)
- **release:** Recognize Governor under QEMU (c981ab1)
- **terminal:** Wait longer for a slow host start (f9ea738)
- **vm:** Reconnect shell and tighten mac guard (ebc0398)
- **vm:** Refuse unknown limactl words in mac guard (85ff8ea)
- **vm:** Keep nss in the macOS mkcert hint (17c8329)

## 0.0.0-preview.7

### Features

- **agent-cli:** Configured MCP server records (125b98b)
- **web:** Add the MCP servers Storybook proposal (2cdebb2)
- **agent-cli:** Attach configured MCP servers (5d8e029)
- **agent-cli:** Add MCP OAuth login and refresh (72992f7)
- **agent-cli:** Mask and attribute MCP tool calls (180c7bc)
- **agent-chat:** Record MCP calls and errors (b0768f1)
- **agent-cli:** Wire MCP settings and history (2878ac4)

### Fixes

- **mcp:** Report start failures and harden OAuth (5afe2ab)
- **grok:** Name nameless MCP calls and outputs (f4a8ad6)

## 0.0.0-preview.6

### Features

- **agent-chat:** Add kept-turn sign-in card copy (e61e492)
- **agent-cli:** Classify sign-in failures (5db56aa)
- **agent-chat:** Keep turns on sign-in expiry (bf594db)
- **execution:** Wait for sign-in in Run Work (270db2f)
- **web:** Show sign-in required Run waits (cedebb0)
- **dev-env:** Qualify the ide route to Governor (1253372)
- **agent-chat:** Collapse finished tool calls (ab1ae85)
- **dev-env:** Guard ports and add base guides (6812757)

### Fixes

- **agent-chat:** Clean up subagent close (62bd87c)
- **agent-chat:** Apply DEV-117 audit A findings (7cbbce0)
- **agent-chat:** Finish turn if login start fails (6f2470f)
- **chat:** Align activity with the conversation (83221d7)
- **editor:** Keep files visible under ui zoom (f0edfd0)
- **dev-env:** Arm derivation cleanup on use (d307750)
- **dev-env:** Mark stackless instances at create (1f4ec1c)

## 0.0.0-preview.5

### Features

- **web:** Mock dev-160 update notice in storybook (e65e780)
- **dev-env:** Install bubblewrap in the guest (f966496)
- **ui:** Toast items and dismissible messages (2767383)
- **transport:** Report read interruptions (7cb8559)
- **shell:** Grouped interruption toast (edaaa93)
- **agent-chat:** Show Subagent model and effort (deef384)
- **release:** Package the sandbox launcher (8bbeaff)
- **agent-cli:** Let the user block an integration (f83a49e)
- **release:** Show in-app update notice (02e0e27)
- **release:** Start in-app upgrades (3811e28)
- **dev-env:** Add mounts and agent forwarding (ad7370c)
- **release:** Automate the release command (390fc00)
- **dev-env:** Add management stack and HTTPS (f8c8f79)
- **dev-env:** Install Governor in the guest (8b399dc)

### Fixes

- **agent-chat:** Clear login card in every chat (deb1590)
- **agent-chat:** Keep final card for joined chats (f167021)
- **agent-chat:** Keep cancel card on next login (45075f7)
- Clear login card in every chat (b2ce868)
- **chat:** Show file link failures as toasts (1153ded)
- **web:** Guard empty states on interrupted reads (a917f92)
- **web:** Address DEV-168 implementation audit (5c672d0)
- **project:** Let users dismiss attention errors (7a30e2f)
- **project:** Dismissible run activity warning (6198446)
- **agent-chat:** Ask User questions as requests (1b9d296)
- **agent-chat:** Show waiting Subagent facts (c6b5a8d)
- **release:** Raise agent cli disk threshold (fa6412e)
- **release:** Keep sandbox check causes readable (96d16ce)
- **chat:** Drop the collapsible progress header (cba7d96)
- **agent-cli:** Reserve the blocked badge height (c1810f6)
- **release:** Address in-app upgrade audits (ef72d88)
- **release:** Settle finished upgrades (411b8d1)
- **release:** Keep upgrade polling alive (b63bba0)
- **dev-env:** Harden mounts and qualification (c1a8b86)
- **release:** Harden release resume and abort (bc9bf0c)
- **dev-env:** Restore the password locked at boot (04c47cf)
- **workbench:** Reconnect reloaded panel windows (4facff0)
- **server:** Serve detached window routes (51ed021)
- **chat:** Keep detached chat state responsive (b8decb8)
- **dev-env:** Close 0255 audit findings (1612432)
