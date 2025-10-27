---
description: Create or update the feature specification from a natural language feature description.
scripts:
  sh: scripts/bash/create-new-feature.sh --json "{ARGS}"
  ps: scripts/powershell/create-new-feature.ps1 -Json "{ARGS}"
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

The text the user typed after `/speckit.specify` in the triggering message **is** the feature description. Assume you always have it available in this conversation even if `{ARGS}` appears literally below. Do not ask the user to repeat it unless they provided an empty command.

Given that feature description, do this:

1. **Generate a concise short name** (2-4 words) for the branch:
   - Analyze the feature description and extract the most meaningful keywords
   - Create a 2-4 word short name that captures the essence of the feature
   - Use action-noun format when possible (e.g., "add-user-auth", "fix-payment-bug")
   - Preserve technical terms and acronyms (OAuth2, API, JWT, etc.)
   - Keep it concise but descriptive enough to understand the feature at a glance
   - Examples:
     - "I want to add user authentication" → "user-auth"
     - "Implement OAuth2 integration for the API" → "oauth2-api-integration"
     - "Create a dashboard for analytics" → "analytics-dashboard"
     - "Fix payment processing timeout bug" → "fix-payment-timeout"

2. **Check for existing branches before creating new one**:
   
   a. First, fetch all remote branches to ensure we have the latest information:
      ```bash
      git fetch --all --prune
      ```
   
   b. Find the highest feature number across all sources for the short-name:
      - Remote branches: `git ls-remote --heads origin | grep -E 'refs/heads/[0-9]+-<short-name>$'`
      - Local branches: `git branch | grep -E '^[* ]*[0-9]+-<short-name>$'`
      - Specs directories: Check for directories matching `specs/[0-9]+-<short-name>`
   
   c. Determine the next available number:
      - Extract all numbers from all three sources
      - Find the highest number N
      - Use N+1 for the new branch number
   
   d. Run the script `{SCRIPT}` with the calculated number and short-name:
      - Pass `--number N+1` and `--short-name "your-short-name"` along with the feature description
      - Bash example: `{SCRIPT} --json --number 5 --short-name "user-auth" "Add user authentication"`
      - PowerShell example: `{SCRIPT} -Json -Number 5 -ShortName "user-auth" "Add user authentication"`
   
   **IMPORTANT**:
   - Check all three sources (remote branches, local branches, specs directories) to find the highest number
   - Only match branches/directories with the exact short-name pattern
   - If no existing branches/directories found with this short-name, start with number 1
   - You must only ever run this script once per feature
   - The JSON is provided in the terminal as output - always refer to it to get the actual content you're looking for
   - The JSON output will contain BRANCH_NAME and SPEC_FILE paths
   - For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot")

3. Load `templates/spec-template.md` to understand required sections.

4. **Question Taxonomy and Generation**: Generate 5-10 prioritized questions covering all mandatory spec sections:
   
   - **Functional scope & user goals** (maps to User Scenarios section)
     - What are the primary user journeys?
     - Who are the actors/users involved?
     - What are the core user objectives?
   
   - **User roles and personas** (if applicable)
     - Are there different user types?
     - What permissions or capabilities differ?
   
   - **Core entities and data model** (maps to Key Entities section)
     - What data or entities are involved? Are there any?
     - What are the key attributes and relationships?
     - What data lifecycle is needed?
   
   - **Success criteria and measurable outcomes** (maps to Success Criteria section)
     - What measurable outcomes define success?
     - What performance targets?
     - What user satisfaction metrics?
   
   - **Edge cases and failure scenarios** (maps to Edge Cases section)
     - What are the boundary conditions?
     - What error/failure modes should be handled?
   
   - **Non-functional requirements** (if applicable)
     - Performance/scale targets?
     - Security/privacy requirements?
     - Reliability/availability expectations?
   
   - **Integration dependencies** (if applicable)
     - External services or APIs?
     - Data import/export requirements?
   
   - **Constraints and assumptions** (if applicable)
     - Technical constraints?
     - Business rules or compliance needs?
   
   **Priority order**: scope definition → user value → data model → quality attributes → edge cases
   
   **Generate exactly 5-10 questions** that comprehensively cover these areas. Adapt question mix based on feature complexity (simple features may need fewer questions, complex features may need all 10).

5. **Interactive Questioning Loop**: Ask questions sequentially to gather all necessary information:
   
   - Present ONE question at a time (never reveal future questions)
   - For each question:
     
     a. **Analyze options**: Review all possible answers and determine the **best option** based on:
        - Best practices for the project type
        - Common patterns in similar implementations
        - Risk reduction (security, performance, maintainability)
        - Alignment with any explicit project goals or constraints visible in the feature description
     
     b. **Present the question**:
        
        - **For multiple-choice questions**:
        
          ```markdown
          ## Question [N]: [Topic]
          
          **Context**: [Why this matters for building a complete spec]
          
          **Recommended:** Option [X] - [1-2 sentence reasoning]
          
          | Option | Description |
          |--------|-------------|
          | A | [Option A description] |
          | B | [Option B description] |
          | C | [Option C description] |
          | D | [Option D description] (add more as needed, up to 5 options) |
          
          You can reply with the option letter (e.g., "A"), accept the recommendation by saying "yes" or "recommended", or provide your own short answer (<=5 words).
          ```
        
        - **For short-answer questions**:
        
          ```markdown
          ## Question [N]: [Topic]
          
          **Context**: [Why this matters for building a complete spec]
          
          **Suggested:** [your proposed answer] - [1-2 sentence reasoning]
          
          Format: Short answer (<=5 words). You can accept the suggestion by saying "yes" or "suggested", or provide your own answer.
          ```
     
     c. **Process user response**:
        - If user replies "yes", "recommended", or "suggested": use your stated recommendation/suggestion as the answer
        - If user provides their own answer: validate it (ensure it fits the format/constraints)
        - If answer is ambiguous: ask for quick disambiguation (stay on same question, don't advance)
        - Record the final answer in working memory
        - Proceed to next question
   
   - **Ask ALL 5-10 questions** before proceeding to spec generation (ensure comprehensive coverage)
   - Never show future questions in advance or skip questions

6. **Spec Generation from Collected Answers**: After ALL questions are answered, build the specification:
   
   a. Load answers from the questioning session
   
   b. Build spec sections in template order using collected answers:
      
      - **User Scenarios & Testing**: Build user stories and acceptance scenarios from functional scope and user goal answers
      - **Requirements**: Generate functional requirements (FR-001, FR-002, etc.) from all relevant answers
      - **Key Entities**: Define entities and relationships from data model answers
      - **Success Criteria**: Create measurable outcomes from success criteria answers (must be technology-agnostic and measurable)
      - **Edge Cases**: List edge cases and failure scenarios from edge case answers
   
   c. Each section must be concrete and testable - NO [NEEDS CLARIFICATION] markers allowed
   
   d. Document assumptions in answers where reasonable defaults were suggested by AI recommendations
   
   e. Use the standard spec template structure, replacing all placeholders with concrete details from answers

7. Write the complete specification to SPEC_FILE using the template structure and collected answers, preserving section order and headings.

8. **Specification Quality Validation**: After writing the spec, validate it against quality criteria:

   a. **Create Spec Quality Checklist**: Generate a checklist file at `FEATURE_DIR/checklists/requirements.md` using the checklist template structure with these validation items:

      ```markdown
      # Specification Quality Checklist: [FEATURE NAME]
      
      **Purpose**: Validate specification completeness and quality before proceeding to planning
      **Created**: [DATE]
      **Feature**: [Link to spec.md]
      
      ## Content Quality
      
      - [ ] No implementation details (languages, frameworks, APIs)
      - [ ] Focused on user value and business needs
      - [ ] Written for non-technical stakeholders
      - [ ] All mandatory sections completed
      
      ## Requirement Completeness
      
      - [ ] Requirements are testable and unambiguous
      - [ ] Success criteria are measurable
      - [ ] Success criteria are technology-agnostic (no implementation details)
      - [ ] All acceptance scenarios are defined
      - [ ] Edge cases are identified
      - [ ] Scope is clearly bounded
      - [ ] Dependencies and assumptions identified
      
      ## Feature Readiness
      
      - [ ] All functional requirements have clear acceptance criteria
      - [ ] User scenarios cover primary flows
      - [ ] Feature meets measurable outcomes defined in Success Criteria
      - [ ] No implementation details leak into specification
      
      ## Notes
      
      - Items marked incomplete require spec updates before proceeding to `/speckit.clarify` or `/speckit.plan`
      ```

   b. **Run Validation Check**: Review the spec against each checklist item:
      - For each item, determine if it passes or fails
      - Document specific issues found (quote relevant spec sections)

   c. **Handle Validation Results**:

      - **If all items pass**: Mark checklist complete and proceed to step 9

      - **If items fail**:
        1. List the failing items and specific issues
        2. Update the spec to address each issue
        3. Re-run validation until all items pass (max 3 iterations)
        4. If still failing after 3 iterations, document remaining issues in checklist notes and warn user

   d. **Update Checklist**: After each validation iteration, update the checklist file with current pass/fail status

9. Report completion with branch name, spec file path, checklist results, number of questions asked, and readiness for the next phase (`/speckit.clarify` or `/speckit.plan`).

**NOTE:** The script creates and checks out the new branch and initializes the spec file before writing.

## General Guidelines

## Quick Guidelines

- Focus on **WHAT** users need and **WHY**.
- Avoid HOW to implement (no tech stack, APIs, code structure).
- Written for business stakeholders, not developers.
- DO NOT create any checklists that are embedded in the spec. That will be a separate command.

### Section Requirements

- **Mandatory sections**: Must be completed for every feature
- **Optional sections**: Include only when relevant to the feature
- When a section doesn't apply, remove it entirely (don't leave as "N/A")

### For AI Generation

This command always asks 5-10 structured questions to build a comprehensive spec. Questions cover all mandatory spec sections to ensure completeness before writing the spec.

When creating this spec:

1. **Always ask questions**: This workflow is question-driven - do not generate the spec from assumptions alone
2. **Ask 5-10 questions**: Generate questions covering the full taxonomy (scope, user goals, data model, success criteria, edge cases, non-functionals, etc.)
3. **Present recommendations**: For each question, provide a recommended option with reasoning based on best practices
4. **Collect all answers**: Wait for user responses to ALL questions before building the spec
5. **Document assumptions**: When user accepts recommendations, document those assumptions in the spec
6. **Think like a tester**: Every requirement must be independently testable
7. **Build concrete specs**: NO [NEEDS CLARIFICATION] markers - questions were already asked upfront

**Question strategy**:

- Adapt question count to feature complexity (simple features: 5 questions, complex: up to 10)
- Prioritize questions by impact: functional scope → user value → data model → quality attributes → edge cases
- Use recommended options to guide users toward best practices when appropriate
- Accept user alternatives when they provide their own short answers (<=5 words for short-answer questions)

### Success Criteria Guidelines

Success criteria must be:

1. **Measurable**: Include specific metrics (time, percentage, count, rate)
2. **Technology-agnostic**: No mention of frameworks, languages, databases, or tools
3. **User-focused**: Describe outcomes from user/business perspective, not system internals
4. **Verifiable**: Can be tested/validated without knowing implementation details

**Good examples**:

- "Users can complete checkout in under 3 minutes"
- "System supports 10,000 concurrent users"
- "95% of searches return results in under 1 second"
- "Task completion rate improves by 40%"

**Bad examples** (implementation-focused):

- "API response time is under 200ms" (too technical, use "Users see results instantly")
- "Database can handle 1000 TPS" (implementation detail, use user-facing metric)
- "React components render efficiently" (framework-specific)
- "Redis cache hit rate above 80%" (technology-specific)
