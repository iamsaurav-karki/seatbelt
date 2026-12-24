# seatbelt

**A seatbelt for your shell.** It intercepts dangerous commands (`rm`, `kubectl`, `terraform`, `git`, SQL), previews the real impact, and asks for confirmation proportional to the damage.

> [!NOTE]
> **Status: design stage.** Nothing is ready to install yet. This document describes what we are building, and details may change.

## The problem

One command in the wrong directory, cluster or database can cause an outage. Existing safeguards tend to fail in two ways:

- **They don't show the impact.** `Are you sure? [y/N]` doesn't tell you that you're about to delete 214 pods in production.
- **They treat every command the same.** When every prompt looks alike, you learn to press `y` without reading.

## The idea

1. **Intercept** a risky command before it runs.
2. **Preview** what it would affect, using read-only checks.
3. **Confirm** with friction that matches the damage. Safe commands run without interruption.

```mermaid
flowchart LR
    cmd[Command] --> match{Risky?}
    match -->|No| run[Run]
    match -->|Yes| preview[Preview impact]
    preview --> score[Score damage]
    score -->|Low| run
    score -->|Medium| yes[Ask y/N]
    score -->|High| type[Type the target name]
    yes -->|Confirmed| run
    type -->|Confirmed| run
    yes -->|Declined| stop[Cancel]
    type -->|Declined| stop
```

### Example

An illustration of the intended experience, not real output:

```text
$ kubectl delete namespace payments

  SEATBELT   HIGH IMPACT
  Context    prod-cluster
  Deletes    1 namespace, 12 deployments, 38 pods, 4 volume claims
  Undo       Not possible without a backup

  Type "payments" to continue:
```

## Planned coverage

| Tool | Example commands | Impact preview |
|---|---|---|
| Files | `rm -rf` | File count, total size, uncommitted or untracked files |
| Kubernetes | `kubectl delete`, `kubectl drain` | Current context, affected resources |
| Terraform | `terraform destroy`, `terraform apply` | Resources to be destroyed or replaced |
| Git | `git push --force`, `git reset --hard`, `git clean` | Commits and changes that would be lost |
| SQL | `DROP`, `TRUNCATE`, `DELETE` or `UPDATE` without `WHERE` | Target database, estimated rows affected |

## Proportional confirmation

| Damage | Example | Response |
|---|---|---|
| **Low** | Deleting a build folder ignored by Git | Runs normally |
| **Medium** | Discarding uncommitted changes | Shows a preview and asks `y/N` |
| **High** | Destroying production resources | Shows a preview and asks you to type the target name |

The score is meant to consider how much is affected, whether it can be undone, and whether the target looks like production.

## Design principles

- **Previews never change anything.** They only use read-only operations.
- **Stay quiet when it's safe.** Too many prompts would train people to ignore them.
- **Be honest about uncertainty.** If the impact can't be determined, say so and ask.
- **Always allow an override.** You stay in control.
- **Keep it local.** Commands and previews are not sent to seatbelt or any third party.

## What it is not

seatbelt is meant to catch honest mistakes. It is not a security boundary, and it does not replace backups, least-privilege access or code review. Scripts and other programs may bypass it.

## Roadmap

- [ ] Choose the interception method and supported shells
- [ ] Core flow: match, preview, score, confirm
- [ ] First integration: `rm`
- [ ] Git and Kubernetes
- [ ] Terraform and SQL
- [ ] Custom rules and production-context settings
- [ ] Installation packages and documentation

## Feedback

Have you ever run a command you wished you could take back? [Open an issue](https://github.com/iamsaurav-karki/seatbelt/issues) and describe what happened. Real stories will help decide what to build first.
