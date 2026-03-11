# 📋 Project Context: Placement Spreadsheet MCP Tool

## Problem Statement

During placement season, students must repeatedly fill their personal and academic details into different company-provided Google Sheets or Excel files. Every company has a different format, making this tedious, error-prone, and time-consuming.

## Proposed Solution

An **MCP (Model Context Protocol) tool** that:
- Stores a student's profile once in a local file
- Intelligently maps profile fields to whatever columns a given spreadsheet uses
- Appends the student's data as a new row with a single command

---

## Requirements

### Supported Platforms
| Platform | Support |
|---|---|
| Google Sheets | ✅ |
| Excel (.xlsx) | ✅ |

### Hosting
- The MCP server will be **hosted** (remote), not local per-machine.
- Students connect their custom MCP client to the hosted server.

### Student Profile Storage
- Stored in a **local JSON or Markdown file** on the student's machine.
- No encryption required.
- Fields include (extensible):
  - `name`
  - `roll_no`
  - `branch`
  - `cgpa`
  - `email`
  - `phone`
  - `resume_link`
  - *(more can be added in future)*

### Spreadsheet Behavior
- Each company's sheet has **different column headers** — no fixed format.
- The tool must **auto-detect column headers** and map them to student profile fields intelligently (using LLM/fuzzy matching).
- Action: **Append a new row** to the sheet with the mapped values.

### Authentication
- **Google Sheets**: Sheets are shared with the student's Google account. OAuth 2.0 flow used.
- **Excel**: Local or cloud-hosted file path provided by the student or via URL.

### MCP Client
- A **custom MCP client** (not Claude Desktop).
- Exposes tools callable by an LLM agent.

---

## User Flow

```
Student sets up profile (once)
        │
        ▼
Company shares spreadsheet link
        │
        ▼
Student invokes MCP tool with:
  - spreadsheet URL / file path
  - (optional) sheet name / tab
        │
        ▼
Tool fetches column headers from sheet
        │
        ▼
Tool auto-maps headers → student profile fields
        │
        ▼
Tool appends student's row to the sheet
        │
        ▼
Confirmation returned to client
```

---

## Key Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| Profile format | JSON file | Simple, machine-readable, easy to edit |
| Column mapping | Smart/fuzzy auto-mapping | Sheets vary per company |
| Auth (Google) | OAuth 2.0 (user's own account) | Sheets are shared with student |
| Hosting | Remote MCP server | Shared service, no per-student install |
| Row action | Append new row | Standard placement form behavior |

---

## Future Enhancements
- Support for more student fields (LinkedIn, GitHub, skills, etc.)
- Duplicate detection (avoid filling same sheet twice)
- Batch fill for multiple companies at once
- Profile versioning (different profiles for different roles)
- Support for Google Forms auto-fill

---

## Tech Stack (Planned)

| Component | Technology |
|---|---|
| MCP Server | Python (`mcp` SDK) |
| Google Sheets API | `google-api-python-client` + OAuth 2.0 |
| Excel support | `openpyxl` |
| Column mapping | Fuzzy string match + LLM assist |
| Profile storage | Local JSON file |
| Hosting | Any Python-compatible server (e.g., Railway, Render, VPS) |
