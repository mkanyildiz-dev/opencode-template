# Jira Workflow

Jira project key: PROJ

## Story-to-Phase Mapping
Edit this table when starting a new project — map each Jira story to a phase.
```
- PROJ-N (Feature Name) → Phase 1
- PROJ-N (Feature Name) → Phase 2
```

## `/jira-plan PROJ-N` Workflow
1. **Identify phase**: Map story key to phase using the table above
2. **Read swarm plan** from `.swarm/plan.json`
3. **Create Jira subtasks**: For each task in the matching phase, create a subtask under the story with the task description and acceptance criteria
4. **Present plan**: Display the subtasks and ask user for approval
5. **Execute**: After approval, execute each task in order. When a task starts → transition its Jira subtask to "In Progress". When completed → transition to "Done"
6. **Report**: Summarize what was done and what subtasks remain

The `@jira` agent handles all Jira operations (read, create, transition, comment).
Do not use `@jira` for code changes — it has no edit permissions.

When the plan references code paths, they live in this repository.
