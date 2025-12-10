# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository Name:** test
**Current State:** Minimal/starter repository
**Primary Branch:** Not specified (using feature branches)
**Last Updated:** 2025-12-10

### Purpose
This is a test repository currently in its initial state with minimal structure.

## Repository Structure

```
.
├── README.md          # Basic repository description
└── CLAUDE.md          # This file - AI assistant guidance
```

### Key Directories
Currently, there are no established directory structures. As the project grows, consider organizing code into:
- `src/` - Source code files
- `tests/` - Test files
- `docs/` - Additional documentation
- `scripts/` - Build and utility scripts
- `config/` - Configuration files

## Development Workflow

### Branch Strategy
- **Feature branches:** Use descriptive branch names prefixed with `claude/` for AI-assisted development
- **Current working branch:** `claude/claude-md-mj091z0z0yx8kxms-01KwA2VCpfEYWstzhK24KoUw`
- Always create feature branches from the main development branch
- Keep branches focused on specific features or fixes

### Git Workflow
1. **Before starting work:**
   ```bash
   git fetch origin
   git status
   ```

2. **Making changes:**
   - Make focused, logical commits
   - Write clear commit messages (imperative mood: "Add feature" not "Added feature")
   - Commit frequently with meaningful checkpoints

3. **Pushing changes:**
   ```bash
   git push -u origin <branch-name>
   ```
   - Branch names must start with `claude/` and match the session ID
   - Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures

4. **Creating pull requests:**
   - Ensure all changes are committed and pushed
   - Include clear description of changes
   - Reference any related issues

## Code Conventions

### General Principles
- **Simplicity first:** Avoid over-engineering; implement only what's needed
- **No premature optimization:** Don't optimize until there's a proven need
- **Clean code:** Write self-documenting code; add comments only when necessary
- **Security awareness:** Watch for common vulnerabilities (XSS, SQL injection, command injection, etc.)

### File Operations
- **Read before modifying:** Always read existing files before making changes
- **Prefer editing over creating:** Modify existing files rather than creating new ones when possible
- **Use appropriate tools:** Use Read/Edit/Write tools instead of bash commands for file operations

### Code Style
To be established as the codebase grows. Consider:
- Consistent naming conventions (camelCase, snake_case, PascalCase)
- Indentation style (spaces vs tabs)
- Line length limits
- Documentation standards

## Testing Strategy

### Test Requirements
Currently no tests exist. As the project grows, consider:
- Unit tests for individual functions/methods
- Integration tests for component interactions
- End-to-end tests for critical workflows
- Test coverage goals (e.g., 80%+)

### Running Tests
```bash
# Commands to be added as test framework is established
```

## Dependencies

### Current Dependencies
None currently installed.

### Adding New Dependencies
When adding dependencies:
1. Document the purpose and justification
2. Prefer stable, well-maintained packages
3. Avoid unnecessary dependencies
4. Update this section with installation instructions

## Common Tasks

### Setting Up Development Environment
```bash
git clone <repository-url>
cd test
# Additional setup steps to be added
```

### Building the Project
```bash
# Build commands to be added
```

### Running the Application
```bash
# Run commands to be added
```

## AI Assistant Guidelines

### Task Approach
1. **Understand first:** Read relevant files before proposing changes
2. **Plan complex tasks:** Use TodoWrite tool for multi-step tasks (3+ steps)
3. **Stay focused:** Only make changes directly requested or clearly necessary
4. **Communicate clearly:** Provide concise, technical explanations

### Tool Usage
- **Parallel execution:** Run independent tool calls in parallel for efficiency
- **Specialized tools:** Use Read/Edit/Write instead of bash for file operations
- **Search strategy:** Use Task tool with Explore agent for codebase exploration
- **Web operations:** Use WebFetch/WebSearch when needing external information

### Code Modification Rules
- ✅ **DO:** Read files before editing them
- ✅ **DO:** Make minimal, focused changes
- ✅ **DO:** Test changes when possible
- ✅ **DO:** Commit with clear messages
- ❌ **DON'T:** Add unrequested features or refactoring
- ❌ **DON'T:** Add unnecessary comments or documentation to unchanged code
- ❌ **DON'T:** Create files when editing would suffice
- ❌ **DON'T:** Use emojis unless explicitly requested

### Security Considerations
- Validate user input at system boundaries
- Avoid command injection vulnerabilities
- Don't commit sensitive data (.env, credentials, secrets)
- Use parameterized queries for database operations
- Sanitize data before rendering in HTML

## Project-Specific Notes

### Current Status
This repository is in its initial state with minimal structure. The following should be established as the project develops:
- Primary programming language(s)
- Framework/library choices
- Build system
- Testing framework
- CI/CD pipeline
- Deployment strategy

### Future Considerations
As this project grows, update this document with:
- Architectural decisions and patterns
- API documentation and endpoints
- Database schema and migration strategy
- Environment variable requirements
- Deployment procedures
- Monitoring and logging approaches

## Resources

### Documentation
- README.md - Basic project information
- This file (CLAUDE.md) - AI assistant guidelines

### External References
- Git documentation: https://git-scm.com/doc
- GitHub documentation: https://docs.github.com

## Changelog

### 2025-12-10
- Initial CLAUDE.md creation
- Documented minimal repository structure
- Established initial conventions and guidelines

---

**Note to AI Assistants:** This is a living document. Update it as the project evolves, conventions are established, and new patterns emerge. Keep it concise and focused on practical guidance.
