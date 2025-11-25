# Novel Outlining Workflow

## Files
- Input: `story_idea.md` - Contains the seed idea for the novel
- Working: `novel_outline.md` - The outline (created and revised by author)
- Working: `editorial_review.md` - Editor's feedback
- Output: `novel_outline.md` - Final approved outline

## Workflow
Execute this 3-step process:

**CRITICAL: Do NOT read file contents. Only pass filenames to agents.**

1. **Author creates outline**:
    - Tell @author: "Read story_idea.md and create novel_outline.md"
    - Wait for status confirmation (e.g., "✓ Created novel_outline.md")
    - Do NOT read novel_outline.md yourself

2. **Editor reviews**:
    - Tell @editor: "Review novel_outline.md and create editorial_review.md"
    - Wait for status confirmation (e.g., "✓ Created editorial_review.md")
    - Do NOT read editorial_review.md yourself

3. **Author revises**:
    - Tell @author: "Revise novel_outline.md based on editorial_review.md"
    - Wait for status confirmation (e.g., "✓ Updated novel_outline.md")
    - Do NOT read the updated novel_outline.md yourself

## Important
- **You are the orchestrator, not a participant**
- Your job: coordinate agents and pass filenames
- Agents handle all file reading/writing
- Keep your context clean - no file content
- Report completion when all 3 steps done