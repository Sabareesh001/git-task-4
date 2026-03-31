# Task 4: Handling Merge Conflicts in Git

## Objective

Learn how to identify, understand, and resolve merge conflicts that occur when combining branches in Git:

- Understand when merge conflicts happen
- Identify conflict markers in files
- Resolve conflicts using different strategies
- Complete a successful merge after resolving conflicts

## Setup Instructions

This task is part of the git-fundamentals project. Ensure you have:

- Git installed on your system
- A local git repository initialized in this directory
- Familiarity with git branches and merge operations
- A code editor (VS Code recommended) with Git conflict resolution UI

## Exercise Overview

Merge conflicts occur when Git cannot automatically merge changes from different branches. This happens when:

- Two branches modify the same lines in a file
- One branch deletes a file that another branch modified
- Both branches add different versions of the same file

### 1. Understanding Merge Conflicts

**When Conflicts Occur:**

```bash
# Scenario: You're on main branch and try to merge feature branch
git merge feature-branch
```

If both branches modified the same lines, Git cannot automatically decide which version to keep.

### 2. Conflict Markers

When a conflict occurs, Git adds special markers to the affected file:

```html
<<<<<<< HEAD (Current Change)
<p>Change 1</p>
=======
<p>Change 2</p>
>>>>>>> branch-2 (Incoming Change)
```

**Marker Breakdown:**

- `<<<<<<< HEAD` - Start of your current branch changes
- `=======` - Separator between current and incoming changes
- `>>>>>>> branch-2` - End of the incoming branch changes (the branch being merged)

### 3. Resolving Conflicts Manually

**Step 1: Open the file with conflicts**

```bash
git status  # See files with conflicts
```

**Step 2: Choose a resolution strategy**

#### Option A: Accept Current Change (Keep your version)

```html
<!-- Remove conflict markers, keep HEAD version only -->
<p>Change 1</p>
```

#### Option B: Accept Incoming Change (Keep the merged branch version)

```html
<!-- Remove conflict markers, keep incoming version only -->
<p>Change 2</p>
```

#### Option C: Accept Both Changes (Keep both)

```html
<!-- Remove conflict markers, keep both versions -->
<p>Change 1</p>
<p>Change 2</p>
```

#### Option D: Manual Resolution (Custom combination)

```html
<!-- Edit to combine or rewrite both versions -->
<p>Change 1 and Change 2 Combined</p>
```

**Step 3: Remove conflict markers**

Always delete the `<<<<<<<`, `=======`, and `>>>>>>>` lines.

**Step 4: Mark as resolved**

```bash
git add <file>           # Stage the resolved file
```

### 4. Using VS Code for Conflict Resolution

VS Code provides a visual interface for resolving conflicts:

**Interactive Options:**

- **Accept Current Change** - Use your version (main/current branch)
- **Accept Incoming Change** - Use the incoming branch version
- **Accept Both Changes** - Keep both modifications
- **Compare Changes** - View side-by-side comparison

**How to Use:**

1. When conflicts are detected, VS Code highlights conflicted sections
2. Click one of the options above the conflict markers
3. VS Code automatically removes the markers and stages the change
4. Continue resolving other conflicts in the file

### 5. Completing the Merge

After resolving all conflicts:

```bash
# 1. Stage all resolved files
git add .

# 2. Verify status (should show no conflicts)
git status

# 3. Complete the merge with a commit
git commit -m "Merge branch 'feature-branch' - resolved conflicts"

# The merge is now complete!
```

### 6. Conflict Resolution Strategies

#### Ours Strategy (Always take current branch)

```bash
git merge -X ours feature-branch
```

- Automatically resolves all conflicts by keeping your version
- Useful when you want to keep most of your changes
- Ignores incoming changes in conflict areas

#### Theirs Strategy (Always take incoming branch)

```bash
git merge -X theirs feature-branch
```

- Automatically resolves all conflicts by taking the incoming version
- Useful for accepting all changes from the feature branch
- Overwrites your changes in conflict areas

#### Recursive Strategy (Default)

```bash
git merge feature-branch
```

- Git's default merge strategy
- Attempts to find the best common ancestor
- Requires manual intervention for conflicts

### 7. Aborting a Merge

If you want to cancel a merge in progress:

```bash
git merge --abort
```

- Reverts to the state before the merge started
- No changes are committed
- Useful if conflicts are too complex or you changed your mind

## Key Conflict Resolution Comparison

| Method              | Use Case                                 | Effort |
| ------------------- | ---------------------------------------- | ------ |
| **Accept Current**  | Keep your version, discard incoming      | Low    |
| **Accept Incoming** | Accept all changes from other branch     | Low    |
| **Accept Both**     | Keep both modifications side-by-side     | Low    |
| **Manual Edit**     | Combine/modify both versions creatively  | High   |
| **Merge -X Ours**   | Auto-resolve conflicts favoring current  | Low    |
| **Merge -X Theirs** | Auto-resolve conflicts favoring incoming | Low    |
| **Merge --abort**   | Cancel merge and start over              | Low    |

## Common Merge Conflict Scenarios

### Scenario 1: Simple Content Conflict

Two branches change the same line differently. Resolve by choosing one version or combining them.

### Scenario 2: Multiple Changes in File

Same file modified in multiple places by different branches. Resolve each conflict section independently.

### Scenario 3: Addition vs Deletion

One branch modifies a file, another deletes it. Decide whether to keep the file or delete it.

### Scenario 4: Both Sides Add the Same File

Both branches create a new file with different content. Choose which version or merge manually.

## Tips for Avoiding Conflicts

- Keep branches focused on small, specific features
- Merge main/develop branch into feature branch regularly
- Communicate with team about who's working on which files
- Use smaller, more frequent commits
- Review and test changes before merging
