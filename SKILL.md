---
name: ant-skill-creator
description: |
  Create new skills from scratch, modify existing skills, test skill performance, 
  and optimize skill descriptions. Use this skill when the user wants to:
  - Create a new skill or agent capability
  - Edit or improve an existing skill
  - Run tests to verify a skill works correctly
  - Optimize when a skill should trigger
  - Package a skill for distribution
  Always use this skill when the user mentions "skill", "create skill", 
  "test skill", "improve skill", or "skill-creator".
---

# Ant Skill Creator

A platform-agnostic skill for creating, testing, and improving AI agent skills.

## How to Start

### On Claude Code or OpenCode:
Type `/ant-skill-creator` to start, or describe what you want to create.

### On Cursor or OpenClaw:
Just describe: "I want to create a skill for X" or "Help me build a skill"
The skill will trigger automatically based on your description.

## Core Workflow

At a high level, creating a skill goes like this:

1. Understand what the skill should do
2. Write a draft of the skill
3. Create test prompts and run them
4. Evaluate results (qualitative and quantitative)
5. Improve the skill based on feedback
6. Repeat until satisfied
7. Package the final skill

---

## Step 1: Understand Requirements

Start by understanding the user's intent. The current conversation might already contain a workflow to capture. Extract answers from the conversation history first, then fill gaps with the user.

Ask these questions:

1. **What should this skill enable the agent to do?**
2. **When should this skill trigger?** (what user phrases/contexts)
3. **What's the expected output format?**
4. **Should we set up test cases?** Skills with objectively verifiable outputs benefit from test cases. Skills with subjective outputs often don't need them.

### Interview and Research

Proactively ask about edge cases, input/output formats, example files, success criteria, and dependencies.

---

## Step 2: Write the SKILL.md

Based on the user interview, fill in these components:

- **name**: Skill identifier
- **description**: When to trigger, what it does. Include both what the skill does AND specific contexts for when to use it. Make descriptions a bit "pushy" to combat undertriggering.

### Skill Structure

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

### Progressive Disclosure

Skills use a three-level loading system:
1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - In context whenever skill triggers (<500 lines ideal)
3. **Bundled resources** - As needed (unlimited, scripts can execute without loading)

### Writing Patterns

Prefer using the imperative form in instructions.

**Defining output formats**:
```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Examples pattern**:
```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

---

## Step 3: Create Test Cases

After writing the skill draft, come up with 2-3 realistic test prompts. Share them with the user for approval.

Save test cases to `evals/evals.json`:

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": [],
      "expectations": [
        "The output includes X",
        "The skill used script Y"
      ]
    }
  ]
}
```

See `references/schemas.md` for the full schema.

---

## Step 4: Execute Tests

Put results in `<skill-name>-workspace/` as a sibling to the skill directory. Within the workspace, organize by iteration (`iteration-1/`, `iteration-2/`, etc.) and within that, each test case gets a directory (`eval-0/`, `eval-1/`, etc.).

### Parallel Execution (Claude Code, OpenCode)

For each test case, launch a subagent in the same turn:

**With-skill run:**
```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any, or "none">
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
- Outputs to save: <what the user cares about>
```

**Baseline run** (same prompt, without skill):
- Save to `without_skill/outputs/`

Launch ALL runs at once so they finish around the same time.

### Sequential Execution (Cursor, OpenClaw)

Run test cases one at a time:

1. Execute test case 1 with skill
2. Save outputs
3. Execute test case 1 without skill (baseline)
4. Save outputs
5. Repeat for test case 2, 3, etc.

### Capture Timing Data

When each run completes, save timing data to `timing.json`:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

---

## Step 5: Evaluate Results

### Quantitative Evaluation (Grading)

For each test case, evaluate assertions against outputs. Read `agents/grader.md` for detailed instructions.

Save results to `grading.json`:

```json
{
  "expectations": [
    {
      "text": "The output includes the name 'John Smith'",
      "passed": true,
      "evidence": "Found in output: 'Extracted names: John Smith'"
    }
  ],
  "summary": {
    "passed": 2,
    "failed": 1,
    "total": 3,
    "pass_rate": 0.67
  }
}
```

### Aggregating Benchmarks

Run the aggregation script:
```bash
python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
```

This produces `benchmark.json` and `benchmark.md`.

### Qualitative Review

Use the eval viewer to review outputs:
```bash
python eval-viewer/generate_review.py <workspace>/iteration-N --skill-name <name>
```

Or present results directly in conversation if the viewer isn't available.

### Analyst Pass

Read `agents/analyzer.md` and analyze benchmark results for patterns:
- Assertions that always pass (non-discriminating)
- High-variance evals (possibly flaky)
- Time/token tradeoffs

---

## Step 6: Iterate and Improve

Based on feedback, improve the skill:

1. **Generalize from feedback** - Don't overfit to specific examples
2. **Keep the prompt lean** - Remove things that aren't pulling their weight
3. **Explain the why** - LLMs are smart; explain reasoning rather than using rigid MUSTs
4. **Look for repeated work** - If test runs all write similar helper scripts, bundle them

### The Iteration Loop

1. Apply improvements to the skill
2. Rerun all test cases into a new `iteration-<N+1>/` directory
3. Review results with the user
4. Read feedback, improve again, repeat

Keep going until:
- The user says they're happy
- The feedback is all empty (everything looks good)
- You're not making meaningful progress

---

## Step 7: Package the Skill (Optional)

Run the packaging script to create a distributable `.skill` file:

```bash
python -m scripts.package_skill <path/to/skill-folder>
```

After packaging, direct the user to the `.skill` file path.

---

## Blind Comparison (Advanced)

For rigorous comparison between two versions, read `agents/comparator.md`. The basic idea: give two outputs to an independent agent without telling it which is which, and let it judge quality. Then analyze why the winner won.

Read `agents/analyzer.md` for post-hoc analysis of comparison results.

---

## Reference Files

- `agents/grader.md` - How to evaluate assertions against outputs
- `agents/comparator.md` - How to do blind A/B comparison
- `agents/analyzer.md` - How to analyze benchmark results
- `references/schemas.md` - JSON structures for evals.json, grading.json, etc.

---

## Repeating the Core Loop

- Figure out what the skill is about
- Draft or edit the skill
- Run tests with and without the skill
- Evaluate the outputs (qualitative + quantitative)
- Repeat until satisfied
- Package the final skill and return it to the user
