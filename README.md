# GitHub MCP Testing

[![GitHub](https://img.shields.io/badge/GitHub-MCP-blue?style=for-the-badge&logo=github)](https://github.com/AkmElias/github-mcp-testing)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Cursor IDE](https://img.shields.io/badge/Cursor-IDE-purple?style=for-the-badge)](https://cursor.sh)

> A test repository demonstrating GitHub MCP (Model Context Protocol) integration capabilities with Cursor IDE

---

## Table of Contents

- [Overview](#overview)
- [What is MCP?](#what-is-mcp)
- [Features](#features)
- [Getting Started](#getting-started)
- [Available MCP Tools](#available-mcp-tools)
- [Use Cases](#use-cases)
- [Configuration](#configuration)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This repository was created entirely using the **GitHub MCP (Model Context Protocol)** integration within **Cursor IDE**. It serves as a demonstration of how AI-powered development tools can seamlessly interact with GitHub's API through the MCP protocol.

The Model Context Protocol enables AI assistants to perform complex GitHub operations directly from within your IDE, making development workflows faster and more efficient.

## What is MCP?

**Model Context Protocol (MCP)** is an open protocol that standardizes how AI applications connect to external data sources and tools. It provides:

- **Standardized Communication**: A unified way for AI models to interact with external services
- **Tool Integration**: Seamless integration of external tools into AI workflows
- **Context Sharing**: Efficient sharing of context between AI models and external systems
- **Security**: Secure authentication and authorization mechanisms

### MCP Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Cursor IDE    │────▶│   MCP Server    │────▶│   GitHub API    │
│   (AI Client)   │◀────│   (Bridge)      │◀────│   (Service)     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Features

### Repository Management
- ✅ Create new repositories (public/private)
- ✅ Fork existing repositories
- ✅ Search repositories by various criteria
- ✅ Manage repository settings

### File Operations
- ✅ Create new files
- ✅ Update existing files
- ✅ Delete files
- ✅ Read file contents
- ✅ Push multiple files at once

### Branch Management
- ✅ Create new branches
- ✅ List all branches
- ✅ Switch between branches

### Pull Requests
- ✅ Create pull requests
- ✅ Update pull requests
- ✅ Merge pull requests
- ✅ Add reviews and comments
- ✅ Request Copilot reviews

### Issues
- ✅ Create issues
- ✅ Update issues
- ✅ Add comments
- ✅ Search issues
- ✅ Assign Copilot to issues

### Releases & Tags
- ✅ List releases
- ✅ Get latest release
- ✅ List tags
- ✅ Get specific tag information

## Getting Started

### Prerequisites

1. **Cursor IDE** - Download from [cursor.sh](https://cursor.sh)
2. **GitHub Account** - Create one at [github.com](https://github.com)
3. **Personal Access Token** - Generate a token with appropriate permissions

### Setting Up GitHub MCP

1. **Install Cursor IDE**
   ```bash
   # Download from https://cursor.sh
   # Follow the installation instructions for your OS
   ```

2. **Configure GitHub MCP Server**
   
   Add the following to your Cursor MCP configuration:
   ```json
   {
     "mcpServers": {
       "github": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-github"],
         "env": {
           "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
         }
       }
     }
   }
   ```

3. **Token Permissions**
   
   Ensure your token has these permissions:
   - `repo` - Full control of private repositories
   - `public_repo` - Access public repositories
   - `admin:org` - (Optional) Organization management
   - `write:discussion` - (Optional) Discussion management

## Available MCP Tools

| Tool Name | Description |
|-----------|-------------|
| `get_me` | Get authenticated user details |
| `create_repository` | Create a new repository |
| `fork_repository` | Fork an existing repository |
| `create_branch` | Create a new branch |
| `list_branches` | List all branches |
| `get_file_contents` | Read file contents |
| `create_or_update_file` | Create or update a file |
| `delete_file` | Delete a file |
| `push_files` | Push multiple files |
| `create_pull_request` | Create a pull request |
| `update_pull_request` | Update a pull request |
| `merge_pull_request` | Merge a pull request |
| `list_pull_requests` | List pull requests |
| `issue_write` | Create or update issues |
| `issue_read` | Read issue details |
| `list_issues` | List all issues |
| `search_repositories` | Search for repositories |
| `search_issues` | Search for issues |
| `search_code` | Search code across repos |
| `list_commits` | List commit history |
| `get_commit` | Get commit details |
| `list_releases` | List all releases |
| `get_latest_release` | Get the latest release |

## Use Cases

### 1. Automated Repository Setup
```
User: "Create a new repository called 'my-project' with a README"
AI: Uses create_repository tool → Creates repo with auto_init
```

### 2. Code Review Assistance
```
User: "Review the latest PR on my-project"
AI: Uses pull_request_read → Analyzes changes → Adds review comments
```

### 3. Issue Management
```
User: "Create an issue for the login bug we discussed"
AI: Uses issue_write → Creates detailed issue with labels
```

### 4. Documentation Updates
```
User: "Update the README with new installation instructions"
AI: Uses get_file_contents → Modifies content → Uses create_or_update_file
```

### 5. Release Management
```
User: "What's the latest release of react?"
AI: Uses get_latest_release → Returns version and changelog
```

## Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_PERSONAL_ACCESS_TOKEN` | Your GitHub PAT | Yes |
| `GITHUB_API_URL` | Custom API URL (for Enterprise) | No |

### Fine-Grained Token Permissions

For enhanced security, use fine-grained tokens with these permissions:

```yaml
Repository Permissions:
  - Contents: Read and write
  - Issues: Read and write
  - Pull requests: Read and write
  - Metadata: Read
  - Administration: Read and write (for repo creation)

Account Permissions:
  - Email addresses: Read (optional)
```

## Examples

### Creating a Repository

```javascript
// MCP Tool Call
{
  "tool": "create_repository",
  "arguments": {
    "name": "my-awesome-project",
    "description": "An awesome project",
    "private": false,
    "autoInit": true
  }
}
```

### Creating a File

```javascript
// MCP Tool Call
{
  "tool": "create_or_update_file",
  "arguments": {
    "owner": "username",
    "repo": "my-repo",
    "path": "src/index.js",
    "content": "console.log('Hello, World!');",
    "message": "Add main entry point",
    "branch": "main"
  }
}
```

### Creating a Pull Request

```javascript
// MCP Tool Call
{
  "tool": "create_pull_request",
  "arguments": {
    "owner": "username",
    "repo": "my-repo",
    "title": "Add new feature",
    "body": "This PR adds an exciting new feature",
    "head": "feature-branch",
    "base": "main"
  }
}
```

## Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** this repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Setup

```bash
# Clone the repository
git clone https://github.com/AkmElias/github-mcp-testing.git

# Navigate to the directory
cd github-mcp-testing

# Start experimenting!
```

## Resources

- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [GitHub MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/github)
- [Cursor IDE Documentation](https://docs.cursor.sh/)
- [GitHub API Documentation](https://docs.github.com/en/rest)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ❤️ using <a href="https://cursor.sh">Cursor IDE</a> and <a href="https://modelcontextprotocol.io/">MCP</a>
</p>

<p align="center">
  <a href="https://github.com/AkmElias">@AkmElias</a>
</p>