# Side-by-Side MCP Server

## TL;DR

The **Side-by-Side MCP Server** empowers your IDE-based AI agent to safely **read Jira tickets**, **apply code changes**, **validate them** against QA criteria, **comment results** back to Jira, and automatically **transition the ticket** to review. This automation loop is managed securely via the Model Context Protocol (MCP) and Docker, ensuring consistent execution regardless of your local environment.

## What problem does this solve?

Development involves more than just writing code; it requires understanding context, executing tasks, verifying results, and updating project trackers. Manually syncing your work with Jira breaks flow and introduces friction.
This tool bridges the gap by allowing your AI agent to:

- **Understand Context**: Read ticket descriptions, goals, and QA requirements directly.
- **Execute & Verify**: Detect "RUN MCP" triggers to start work and self-verify against defined goals.
- **Sync Status**: Automatically update Jira statuses and leave detailed comments on progress.

## Workflow

1.  **Agent connects to Jira**: The agent authenticates and retrieves your assigned tickets.
2.  **Tickets are loaded into session**: Active tickets are cached for the session.
3.  **Ticket description is parsed**: The system looks for specific tags like goals and triggers.
4.  **RUN MCP trigger is detected**: If found, the agent is alerted that a task is ready for execution.
5.  **Agent executes task**: The agent reads the code, implements changes, and verifies them.
6.  **QA section is validated**: The agent checks the work against the `QA` criteria in the ticket.
7.  **Comment is added to Jira**: A report of the work (and any verification proofs) is posted as a comment.
8.  **Ticket transitions to In Review**: Finally, the ticket is moved to the "In Review" status.

## What is Side-by-Side?

**Side-by-Side** is an optional authentication and capability layer that can be used alongside this MCP server to provide enhanced session management or specific enterprise integration features.

## Configuration

To use this server, you must provide configuration parameters.

### Minimal Configuration (Required)

These 4 variables are the minimum needed to get started:

```bash
JIRA_URL=https://your-domain.atlassian.net
JIRA_AUTH=YOUR_BASE64_AUTH
SIDE_BY_SIDE_PROJECT=SBS
SIDE_BY_SIDE_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
SIDEBYSIDE_EMAIL=your-email@test.com
SIDEBYSIDE_UUID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Full Configuration Reference

The remaining variables customize workflow behavior, status handling, and Side-by-Side integration.

| Parameter                            | Type    | Required | Description                                                                     |
| ------------------------------------ | ------- | -------- | ------------------------------------------------------------------------------- |
| `JIRA_URL`                           | URL     | **Yes**  | The base URL of your JIRA instance (e.g., `https://your-domain.atlassian.net`). |
| `JIRA_AUTH`                          | String  | **Yes**  | Base64 encoded `username:api_token`.                                            |
| `SIDE_BY_SIDE_PROJECT`               | String  | **Yes**  | The Jira project key prefix (e.g., `SBS`) to restrict ticket access.            |
| `SIDE_BY_SIDE_KEY`                   | UUID    | **Yes**  | A valid UUID key for the Side-by-Side integration.                              |
| `JIRA_CURRENT_DEV_USER`              | String  | No       | The display name of the current developer (e.g., `Dev2-AI`).                    |
| `JIRA_TICKET_PREVIOUS_STATUS`        | String  | No       | Status to look for previous tickets (e.g., `Analysis`).                         |
| `JIRA_TICKET_STATUS_PROGRESS`        | String  | No       | Status for tickets in progress (e.g., `In Progress`).                           |
| `JIRA_TICKET_STATUS_REVIEW`          | String  | No       | Status identifying tickets in review (e.g., `In Review`).                       |
| `JIRA_TICKET_STATUS_BLOCK`           | String  | No       | Status for blocked tickets (e.g., `Block`).                                     |
| `JIRA_TICKET_TRANSITION_NOT_ALLOWED` | String  | No       | Status identifying tickets not allowed for transition (e.g., `Done`).           |
| `SIDEBYSIDE_URL`                     | URL     | No       | URL for Side-by-Side login.                                                     |
| `SIDEBYSIDE_EMAIL`                   | String  | **Yes**  | Email for Side-by-Side login.                                                   |
| `SIDEBYSIDE_UUID`                    | String  | **Yes**  | UUID for Side-by-Side login.                                                    |
| `SIDEBYSIDE_MCP_GOAL_TAG`            | String  | No       | Tag to identify Goal section (default `<b>Goal:</b>`).                          |
| `SIDEBYSIDE_MCPRUN_GOAL_TAG`         | String  | No       | Tag to identify the trigger action (default `<li>RUN MCP`).                     |
| `SIDEBYSIDE_MCPRUN_TRIGGER`          | Boolean | No       | Enable/disable trigger parsing (default `true`).                                |

#### How to generate JIRA_AUTH

1. Encode your credentials:
   ```bash
   echo -n "email@example.com:your_api_token" | base64
   ```
2. Use the output string as the value for `JIRA_AUTH`.

See [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens) for generating your token.

## Running with Docker (Required)

This MCP server is designed to run as a Docker container to ensure environment consistency.

### 1. Run the Container

Start the container with the name `sidebyside`. This creates a long-running instance that your IDE will execute commands against.

```bash
docker run -d \
  --name sidebyside \
  leonmex/mcp-side-by-side:v1.0.1
```

_Note: In a real production or persistent setup, you would pass the environment variables here if you wanted them baked into the container session, but typically for MCP we inject them via the `docker exec` command in the client config._

### 2. Verify It's Running

Check the status of the container:

```bash
docker ps --filter "name=sidebyside"
```

### 3. Test Internal Process (Optional)

You can verify the image is working correctly by running the node process directly to see it start up:

```bash
docker exec -it sidebyside node dist/index.js
```

Output:

```
MCP JIRA Side-by-Side Server running on stdio
Loaded Configuration Project: ...
```

## Setup with VS Code / Antigravity

This configuration assumes the MCP server is already running in a Docker container named `sidebyside` (as set up above).

Add this to your `mcpServers` configuration:

```json
{
  "mcpServers": {
    "side-by-side-mcp": {
      "command": "docker",
      "args": [
        "exec", // Execute a command in a running container
        "-i", // Interactive mode (keep stdin open)
        "-e",
        "JIRA_URL=https://your-domain.atlassian.net",
        "-e",
        "JIRA_AUTH=YOUR_BASE64_AUTH",
        "-e",
        "SIDE_BY_SIDE_PROJECT=SBS",
        "-e",
        "SIDE_BY_SIDE_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        // ... (Add other optional variables as needed)
        "sidebyside", // The container name
        "node",
        "dist/index.js" // The command to run inside the container
      ]
    }
  }
}
```

**Why `docker exec`?**
We use `docker exec` to run a fresh process inside the existing `sidebyside` container for each MCP connection, injecting the specific environment variables for that session.

## Available Tools

- **`connect-with-jira-client`**: Connects to the Jira client using the configured credentials and retrieves the Account ID.
- **`get-session-tickets`**: Retrieves the list of Jira tickets currently stored in the session.
- **`jira-verify-connection`**: Verifies that the Jira connection is valid.
- **`refresh-tickets-information`**: Refreshes the ticket information from Jira.
- **`jira-update-ticket-status`**: Changes status (e.g., `issueKey=SBS-123`, `targetStatus=In Progress`).
- **`jira-add-comment`**: Adds a comment to a Jira ticket (e.g., walkthrough outcomes).

## Usage Guide

### Triggering Actions from Jira Tickets

To automate work, structure your Jira ticket description effectively.

#### Detection & Behavior

When the `refresh-tickets-information` tool runs, it parses the ticket. If it finds the **RUN MCP** tag, it flags the ticket.

- **Visual Indicator**: `🚨 TRIGGERED 🚨: READY TO START PROCESS`
- **Signal**: This tells the AI agent "This ticket is ready for you to work on."

#### Concrete Example

Here is how a well-structured Jira ticket Description should look:

> **Description:**
> We need to update the login page to include a "Forgot Password" link. Currently, users are stuck if they lose their credentials.
>
> **Goal:**
>
> <ul>
>   <li>Add "Forgot Password" link below the login button</li>
>   <li>Ensure it redirects to /recover-password</li>
>   <li>RUN MCP</li>
> </ul>
>
> **QA:**
>
> 1. Verify the link appears on the login page.
> 2. Click the link and verify it goes to the recovery page.

_Note: The `<li>RUN MCP</li>` inside the Goal list is what triggers the automation._

### Ticket Best Practices

To mitigate hallucinations and improve quality, always include:

1.  **Description**: Context on _why_ and _what_ (current state vs desired state).
2.  **Goal**: Explicit success criteria. Use the `<b>Goal:</b>` tag.
3.  **QA**: Verification steps. This helps the agent self-correct.

## Failure Modes & Safeguards

- **Status Transition Fails**: If the agent tries to move a ticket to a status that isn't allowed (e.g. strict workflow rules), the tool will return an error message explaining the valid transitions.
- **Missing QA**: If QA sections are missing, the agent may not know how to verify its work. It's best practice to always include them.
- **Connection Issues**: If `jira-verify-connection` fails, check your `JIRA_AUTH` and `JIRA_URL`. Ensure the Docker container has internet access.

## Who should use this?

This MCP server is ideal for teams that:

- Use **Jira** as their source of truth for development tasks.
- Run **AI agents** inside IDEs (like VS Code or Antigravity).
- Want **controlled, auditable automation** of their development workflow.
- Require tasks to undergo **status transitions** and **commenting** as part of the definition of done.
