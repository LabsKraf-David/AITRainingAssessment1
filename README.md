# AI Training Assessment 1

A VS Code workspace with custom agents and MCP servers configured for web UI automation and spreadsheet manipulation.

## Quick Start

This workspace includes two specialized custom agents:

### 1. **Playwright Agent** — Web UI Automation & Testing
Automate browser interactions, test web UIs, and validate page behavior.

**Invoke with:** `/playwright`

**Example tasks:**
- `Navigate to www.google.com and take a screenshot`
- `Click the login button and fill in the email field with test@example.com`
- `Fill out the contact form and submit it`
- `Wait for the success message and validate the page updated`

**Available tools:** click, type, navigate, fill forms, select options, hover, wait, snapshot, screenshot

---

### 2. **Excel Agent** — Spreadsheet Data Manipulation
Read, write, and format data in Excel files. Create tables and manage spreadsheet workflows.

**Invoke with:** `/excel`

**Example tasks:**
- `Read all values from Sheet1, range A1:F50`
- `Write employee names and salaries to columns A and B`
- `Format cells A1:F1 as bold headers with blue background`
- `Create a table from the data in Sheet1 A1:D100`
- `Format column B as currency with 2 decimal places`

**Available tools:** describe sheets, read cells, write cells, format ranges, screenshot

---

## MCP Server Configuration

This workspace is configured with two Model Context Protocol (MCP) servers:

### Playwright MCP Server
- **Command:** `npx @playwright/mcp@latest`
- **Purpose:** Enables browser automation, page navigation, element interaction, and validation

### Excel MCP Server
- **Command:** `npx @negokaz/excel-mcp-server`
- **Environment:** `EXCEL_MCP_PAGING_CELLS_LIMIT: 4000`
- **Purpose:** Enables Excel file operations (read, write, format, table creation)

Both servers are configured in [.vscode/mcp.json](.vscode/mcp.json).

---

## Project Structure

```
AITrainginAssessment1/
├── .github/
│   └── agents/
│       ├── playwright.agent.md      # Playwright agent definition
│       └── excel.agent.md           # Excel agent definition
├── .vscode/
│   └── mcp.json                     # MCP server configuration
└── README.md                        # This file
```

---

## Agent Details

### Playwright Agent (`.github/agents/playwright.agent.md`)

**When to use:**
- Automate web page interactions (clicks, form filling, navigation)
- Test UI functionality and validate page states
- Complete multi-step workflows (login → dashboard → settings)
- Extract page information or take screenshots

**Tool restrictions:** Browser-only tools (no file editing)

**Best practices:**
1. Take a snapshot before automating to identify correct selectors
2. Use element descriptions for clarity
3. Wait for expected elements before interacting
4. Verify with screenshots after completion

---

### Excel Agent (`.github/agents/excel.agent.md`)

**When to use:**
- Read and write cell data in Excel sheets
- Format cells (colors, fonts, borders, number formats)
- Create tables and organize data structures
- Screenshot or inspect sheet contents
- Bulk data operations

**Tool restrictions:** Excel-only tools (no code editing)

**Best practices:**
1. Start with `describe_sheets` to understand sheet structure
2. Use `screen_capture` to verify locations before writing
3. Specify ranges clearly to avoid overwrites (e.g., "A1:C10")
4. Apply formatting consistently across related data
5. Take final screenshots as proof

---

## Using the Agents

### In VS Code Chat

Invoke a custom agent by prefixing your message with the agent name:

```
/playwright Navigate to GitHub and take a screenshot of the homepage
```

```
/excel Read all sales data from Sheet1, range A1:D100
```

### Direct Requests

You can also ask the default agent to use a specific agent:

```
Use the Playwright agent to automate logging into the application
```

---

## Setting Up Your Own Agents

To create additional custom agents:

1. Create a new `.agent.md` file in [.github/agents/](.github/agents/)
2. Define the agent with:
   - Name and description
   - Supported tools
   - Use cases and best practices
3. Invoke with `/<agent-name>` in chat

Example structure:
```markdown
---
name: my-agent
description: What this agent does
argument-hint: Example input
tools: ['tool1', 'tool2', 'tool3']
---

## Purpose
Clear description of the agent's specialization.

## When to Use
Guidelines for when to invoke this agent.

## Best Practices
Tips for effective usage.
```

---

## Resources

- [Playwright MCP Documentation](https://github.com/models/openai/claude-3.5-sonnet) — Browser automation library
- [Excel MCP Server](https://www.npmjs.com/package/@negokaz/excel-mcp-server) — Spreadsheet operations
- VS Code Chat Agents — Use `/` to list available agents in chat

---

## Notes

- Both MCP servers must be installed via npm/npx when first used
- The Excel server uses pagination to handle large datasets efficiently (limit: 4000 cells per read)
- Custom agents are workspace-specific and defined in [.github/agents/](.github/agents/)