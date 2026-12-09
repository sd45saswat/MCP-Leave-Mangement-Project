# AI-Powered Leave Management MCP Server

An AI-assisted leave management system built with the **Model Context Protocol (MCP)**. It allows an AI client to interact with a mock employee leave database through structured tools, helping users check leave balances, review leave usage, and submit leave applications using natural-language requests.

> **Project note:** The supplied starter README describes a Python MCP server, a mock leave database, and Claude Desktop integration. The demonstration screenshot below shows a connected leave-management integration checking an employee's balance and applying a one-day leave. This README documents the implementation workflow and expected architecture; adjust tool names, database fields, and client configuration to match the exact source code in your repository.

---

## 1. Project Overview

### Problem statement

Employees and HR teams often need to perform routine leave-management tasks such as:

- Checking an employee's remaining leave balance.
- Reviewing leave history and previously used days.
- Applying for leave on a specified date.
- Confirming ambiguous dates before submitting an application.
- Updating the leave balance after a successful application.

These tasks can involve repeatedly navigating HR systems or contacting an administrator. This project demonstrates how an AI assistant can make those interactions conversational while keeping the actual operations in a dedicated MCP server.

### Proposed solution

The MCP server exposes leave-management operations as tools. An MCP-compatible AI client discovers those tools and calls them when a user makes a relevant request. The server validates the request, interacts with the mock leave database, and returns a structured result that the AI client can explain in natural language.

### Key capabilities demonstrated

| Capability | Example request |
|---|---|
| Check leave balance | “How many leaves does employee E001 have?” |
| View leave history | “Show the leave history for E001.” |
| Apply for leave | “E001 wants to apply for leave on 4 July 2027.” |
| Clarify missing or ambiguous details | Confirm the year or duration before submitting |
| Update balance | Deduct the approved/applied leave day from the available balance |

*The screenshot demonstrates balance lookup and a one-day leave application. Other capabilities should be tested against the tools actually implemented in the server.*

---

## 2. Technology Stack

- **Python** — server-side implementation.
- **MCP (Model Context Protocol)** — standard interface through which an AI client can discover and call server tools.
- **uv** — Python project and dependency management.
- **Mock leave database** — sample employee and leave records used by the server.
- **Claude Desktop / compatible MCP client** — client application used to connect to the server and interact with its tools.

---

## 3. Architecture

```text
┌───────────────────────────────────────────┐
│             User / HR Employee            │
│       Natural-language leave request      │
└─────────────────────┬─────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────┐
│              AI Client                    │
│     Understands request and selects tool  │
│       (e.g. Claude Desktop)                │
└─────────────────────┬─────────────────────┘
                      │ MCP tool call
                      ▼
┌───────────────────────────────────────────┐
│             Python MCP Server             │
│                                           │
│  1. Receive tool arguments                │
│  2. Validate employee/date/details        │
│  3. Execute leave-management operation    │
│  4. Return structured result              │
└─────────────────────┬─────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────┐
│             Mock Leave Database           │
│   Employee records • Leave balances       │
│              • Leave history              │
└─────────────────────┬─────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────┐
│       Result returned through MCP         │
│       AI client presents the answer       │
└───────────────────────────────────────────┘
```

### Request lifecycle

1. The user submits a request in the AI client.
2. The AI client identifies the relevant leave-management operation.
3. It calls the corresponding MCP tool with the required arguments.
4. The Python MCP server validates the input.
5. The server reads from or writes to the mock leave database.
6. The server returns the operation result to the AI client.
7. The AI client presents the result in natural language.

**Important:** The AI client handles the conversation and tool selection. The MCP server performs the data operation. The database remains the source of truth for employee leave records.

---

## 4. Project Setup

### Prerequisites

Install the following before starting:

- Python (use a version supported by your project dependencies).
- `uv` package manager.
- Claude Desktop or another MCP-compatible client.
- Git (recommended for version control).

Verify the installations:

```bash
python --version
uv --version
```

### Step 1 — Install uv

If `uv` is not installed, install it using pip:

```bash
pip install uv
```

Verify:

```bash
uv --version
```

### Step 2 — Create the project directory

Create a new Python project:

```bash
uv init my-first-mcp-server
cd my-first-mcp-server
```

This initializes the project files and provides a starting point for the MCP server.

### Step 3 — Install or update required dependencies

Install the MCP package required by the implementation. For the starter workflow, the MCP command-line interface is used to install the server into Claude Desktop.

```bash
uv add "mcp[cli]"
```

If you encounter a `typer`-related compatibility or type error, the original starter instructions recommend:

```bash
pip install --upgrade typer
```

Use the dependency versions that are compatible with the MCP SDK version used by your code.

### Step 4 — Create the server file

Create or open:

```text
main.py
```

Implement the Python MCP server in this file. The server should:

1. Initialize the MCP server.
2. Load or connect to the mock leave database.
3. Define the leave-management tools.
4. Validate the arguments received by each tool.
5. Execute the relevant database operation.
6. Return a clear result or error message.

### Step 5 — Design the leave-management data

At minimum, the mock data needs to represent:

- An employee identifier (for example, `E001`).
- The employee's available leave balance.
- Leave applications or leave-history records.

A conceptual example (not a claim about the exact schema in this repository):

```text
Employee
├── employee_id
└── remaining_leave_days

LeaveRecord
├── employee_id
├── leave_date
├── number_of_days
└── status
```

Keep the database access logic separate from the MCP tool definitions where practical. This makes the project easier to test and extend.

### Step 6 — Implement the MCP tools

Expose the operations required by the application as MCP tools. A typical implementation plan is:

| Tool responsibility | Input to validate | Expected operation |
|---|---|---|
| Get leave balance | Employee ID | Read and return remaining leave days |
| Get leave history | Employee ID | Return the employee's leave records |
| Apply for leave | Employee ID, date, duration | Validate request, record application, and update balance according to the project's rules |

For every tool:

- Validate that the employee exists.
- Validate required arguments and date formats.
- Check that the requested leave duration is valid.
- Prevent a balance from becoming negative.
- Return a useful success or error response.
- Update the database only after the request passes validation.

For date-sensitive requests, do not silently guess a missing year. Ask the user to confirm the intended date before submitting the application. Also define how weekends, holidays, duplicate applications, and leave approval are handled before treating the server as production-ready.

### Step 7 — Run and validate the server

Run the server using the command and transport expected by the implementation. Check the terminal output for import errors, dependency errors, or server startup failures.

Before connecting the AI client, test each operation with valid and invalid inputs. Confirm that a successful leave application is persisted and that the balance changes exactly once.

---

## 5. Connect the MCP Server to Claude Desktop

The original starter workflow uses the MCP CLI to install the server into Claude Desktop.

From the project directory, run:

```bash
uv run mcp install main.py
```

Then:

1. Wait for the installation command to complete.
2. Close any running Claude Desktop process.
3. If it remains open in the background, end the process using Task Manager.
4. Restart Claude Desktop.
5. Open the available integrations/tools area.
6. Confirm that the leave-management server and its tools are visible.
7. Start a conversation and test a read-only request first, such as checking an employee's leave balance.

If the server does not appear, verify the Python environment, the `main.py` path, dependency installation, and the MCP client configuration generated by the install command.

> MCP client configuration can vary by client and SDK version. Follow the configuration format generated or documented for the version you are using; do not copy a configuration snippet from a different version without checking it.

---

## 6. End-to-End Testing

Use test records from the mock database. The following scenarios describe the expected behaviour; substitute employee IDs and values that exist in your own data.

| Test | User request | Expected result |
|---|---|---|
| Balance lookup | “How many leaves does employee E001 have?” | Return the current balance for E001 |
| Leave history | “Show the leave history for E001.” | Return the leave records for E001 |
| Apply one day | “E001 wants to apply for leave on 4 July 2027.” | Validate and submit the one-day request if eligible |
| Ambiguous date | “Apply leave for 4 July.” | Ask the user to confirm the year if it cannot be determined safely |
| Unknown employee | “Check leave balance for E999.” | Return a clear employee-not-found response |
| Insufficient balance | Request more leave than available | Reject the request without changing the balance |
| Duplicate request | Submit the same leave request again | Apply the project's duplicate-request rule and avoid unintended double deduction |

### Demonstrated workflow

The attached screenshot shows this interaction:

1. The user asks for employee `E001`'s remaining leave.
2. The integration returns **18 leave days remaining**.
3. The user asks to apply for leave.
4. The assistant notices that the requested date needs a year confirmation.
5. The user confirms **4 July 2026**.
6. The leave application is submitted for one day.
7. The displayed remaining balance becomes **17 days**.

This is a demonstration of the connected leave-management workflow, not evidence of production HR-system integration or approval by an HR administrator.

---

## 7. Project Output

### Leave balance lookup and leave application

![Leave Management MCP Server — end-to-end demonstration](assets/leave-management-demo.webp)

*Output: employee E001's balance is retrieved as 18 days. After the one-day leave application for 4 July 2026, the displayed balance is 17 days.*

---

## 8. Suggested Repository Structure

The following is a recommended structure for organizing the project. Keep the actual filenames in your repository if they differ.

```text
my-first-mcp-server/
│
├── main.py                  # MCP server and tool registration
├── database.py              # Mock database access (if separated)
├── requirements.txt         # Dependencies (if using pip)
├── pyproject.toml           # Project metadata and uv dependencies
├── README.md                # Project documentation
│
└── assets/
    └── leave-management-demo.webp
```

---

## 9. Limitations

- The starter project describes interaction with a **mock leave database**, not a live enterprise HRMS.
- The screenshot demonstrates a sample employee and a sample leave transaction.
- Authentication, role-based authorization, manager approval, audit logging, and integration with a real HR database are not established by the supplied starter README.
- Leave policies such as weekends, public holidays, carry-forward rules, and different leave categories need to be implemented explicitly.
- A production deployment would require secure storage, access controls, transaction safety, monitoring, and appropriate privacy protections.

---

## 10. Future Enhancements

- Connect to a persistent database such as PostgreSQL or MySQL.
- Add employee authentication and role-based access for employees, managers, and HR administrators.
- Introduce manager approval and rejection workflows.
- Support casual leave, sick leave, earned leave, and other configurable leave types.
- Add holiday calendars and working-day calculations.
- Maintain an audit trail for every leave request and balance change.
- Integrate with an existing HRMS or employee directory.
- Add automated unit and integration tests.
- Deploy the MCP server in a secured environment and connect supported clients.

---

## 11. Learning Outcomes

Through this project, the implementation workflow covers:

- Understanding the role of MCP in connecting AI clients with external tools.
- Creating a Python-based MCP server.
- Exposing application functionality through callable tools.
- Connecting an MCP server to a client such as Claude Desktop.
- Separating conversational interaction from backend data operations.
- Validating requests and managing state changes in a mock database.

---

## 12. Author / Credits

This project is based on the supplied Codebasics / LearnerX starter material, with this README expanded to document the project workflow and demonstration.

The original starter file includes the notice:

> All rights reserved. Codebasics Inc. LearnerX Pvt Ltd.

Retain the original attribution and licensing terms when publishing or redistributing the source code. Add your own name, repository link, and contact details here if appropriate.
