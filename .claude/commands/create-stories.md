---
description: Generate Jira user stories from a PRD
argument-hint: <path-to-prd> [--project PROJECT_KEY] [--epic EPIC_KEY]
---

# Create Jira Stories from PRD

Generate structured user stories from a Product Requirements Document. When Jira MCP is configured, automatically creates the stories in Jira.

**Input**: $ARGUMENTS

---

## Phase 1: LOAD

Read the PRD file provided as input. If no path given, look for:
1. `.agents/PRDs/*.prd.md` files
2. `PRD.md` at project root
3. Ask the user which PRD to use

Extract:
- User stories already defined in the PRD
- Acceptance criteria from success criteria and requirements
- Implementation phases and their deliverables
- Technical constraints and dependencies

Parse optional flags from arguments:
- `--project` or `-p`: Jira project key (e.g., `RH`, `PROJ`)
- `--epic` or `-e`: Existing epic key to link stories to (e.g., `RH-42`)

---

## Phase 2: ANALYZE

### Break Down into Stories

For each feature or requirement in the PRD:

1. **Create a user story** in the format:
   ```
   As a [user type], I want to [action], so that [benefit]
   ```

2. **Define acceptance criteria** (3-5 per story):
   ```
   Given [context], when [action], then [expected result]
   ```

3. **Estimate complexity**: Small / Medium / Large
   - Small: Single file change, clear implementation
   - Medium: Multiple files, some design decisions
   - Large: Cross-cutting concerns, architecture changes

4. **Identify dependencies** between stories

### Story Categories

Group stories by type:
- **Feature**: New functionality (Jira type: Story)
- **Enhancement**: Improvement to existing functionality (Jira type: Story)
- **Bug**: Fix for known issues (Jira type: Bug)
- **Technical**: Infrastructure, refactoring, tooling (Jira type: Task)
- **Spike**: Research or investigation needed (Jira type: Task)

---

## Phase 3: STRUCTURE

### For Each Story, Create

```markdown
## [STORY-ID] Story Title

**Type**: Feature | Enhancement | Technical | Spike
**Jira Type**: Story | Task | Bug
**Priority**: High | Medium | Low
**Complexity**: Small | Medium | Large
**Phase**: (from PRD implementation phases)
**Labels**: (relevant labels like `frontend`, `backend`, `api`, `database`)

### Description
As a [user type], I want to [action], so that [benefit].

### Acceptance Criteria
- [ ] Given [context], when [action], then [result]
- [ ] Given [context], when [action], then [result]
- [ ] Given [context], when [action], then [result]

### Technical Notes
- Key implementation details
- Files likely to be modified
- Patterns to follow (reference CLAUDE.md or project conventions)

### Dependencies
- Blocked by: [other story IDs]
- Blocks: [other story IDs]
```

### Ordering

Order stories by:
1. Phase (from PRD implementation phases)
2. Dependencies (blocked stories come after their blockers)
3. Priority (High first within each phase)

---

## Phase 4: VALIDATE

Before output, verify:
- [ ] Every PRD requirement maps to at least one story
- [ ] No story is too large (break down if > 1 day of work)
- [ ] Acceptance criteria are testable and specific
- [ ] Dependencies form a valid DAG (no circular dependencies)
- [ ] Stories cover the full SDLC: types, validation, services, routes, UI, tests
- [ ] Each story can be independently reviewed and merged

---

## Phase 5: OUTPUT

Create the directory if it doesn't exist: `mkdir -p .agents/stories`

Save the stories to `.agents/stories/` directory as a markdown file.

---

## Phase 6: JIRA INTEGRATION (when MCP is available)

**Check if the Jira MCP server is available.** If Jira MCP tools are accessible (e.g., `jira_create_issue`, `jira_search`), offer to push stories directly to Jira.

### If Jira MCP IS available:

1. **Ask the user** before creating issues:
   ```
   I've generated {count} stories. Would you like me to create these in Jira?
   - Project: {PROJECT_KEY} (or ask if not provided via --project)
   - Epic: {EPIC_KEY} (or ask if not provided via --epic)
   ```

2. **If user confirms**, create issues in Jira:
   - Use `jira_create_issue` for each story with:
     - `project`: The project key
     - `issuetype`: Map from story category (Story, Task, Bug)
     - `summary`: Story title
     - `description`: Full description + acceptance criteria formatted in Jira markdown
     - `priority`: Map High/Medium/Low to Jira priorities
     - `labels`: From the Labels field
   - Use `jira_link_to_epic` to link each story to the epic (if provided)
   - Use `jira_add_comment` to add technical notes as a comment on each issue

3. **Report created issues**:
   ```markdown
   ## Jira Issues Created

   | Key | Title | Type | Priority |
   |-----|-------|------|----------|
   | RH-101 | Story title | Story | High |
   | RH-102 | Story title | Task | Medium |
   ...

   **Epic**: RH-42
   **Project**: RH
   **Board URL**: https://your-org.atlassian.net/jira/software/projects/RH/board
   ```

### If Jira MCP is NOT available:

Output the stories as markdown only and note:
```
Jira MCP is not configured. To push stories to Jira automatically:
1. Get an API token from https://id.atlassian.com/manage/api-tokens
2. Configure .mcp.json with your Jira credentials
3. Re-run this command
```

---

## Tips

- Keep stories small enough to complete in 1-2 days
- Acceptance criteria should be verifiable without asking the author
- Technical stories need acceptance criteria too (build passes, tests pass, etc.)
- Include a "definition of done" story if the team doesn't have one
- Reference the PRD section for each story so reviewers can trace back
- When pushing to Jira, the story descriptions use Jira wiki markup (not GitHub markdown)
