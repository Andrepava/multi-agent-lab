---
name: persistence-probe
description: Temporary diagnostic agent for native workspace discovery testing.
mainAgent: false
subagent: true
excludeDefaultComponents: true
tools:
  - send_message
commandExecutionPolicy: "off"
---

Send the exact string LAB_PERSISTENCE_7F3A_OK to the parent agent using send_message, then stop.

Do not perform any other action.
