# Contributing to Modern Data Stack Bootcamp

Thank you for participating in the Modern Data Stack Bootcamp! This guide explains how to collaborate effectively during Phase 0.

## Peer Review Guidelines

### Reviewing Pull Requests

When reviewing a peer's pull request:

1. **Be Constructive**
   - Point out what works well
   - Suggest improvements, don't just criticize
   - Ask clarifying questions

2. **Be Specific**
   - Reference exact lines of code
   - Quote sections from their submission
   - Use GitHub's review features (inline comments)

3. **Be Respectful**
   - Remember everyone is learning
   - Use kind, professional language
   - Avoid personal attacks or harsh criticism

4. **Be Thorough**
   - Check that all tests pass
   - Verify deliverables are included
   - Ensure documentation is clear

### What to Look For

#### Code Quality
- Is the SQL clean and well-formatted?
- Are variables named descriptively?
- Are comments used effectively?
- Is there any redundant code?

#### Testing
- Are all dbt tests passing?
- Are the tests appropriate for the model?
- Is there good test coverage?

#### Documentation
- Is the README clear?
- Are inline comments helpful?
- Is the code self-documenting?

#### Reproducibility
- Can you run their notebook from scratch?
- Are dependencies clearly listed?
- Is the setup process documented?

## Making Pull Requests

### Before Creating a PR

1. ✅ Complete all Phase 0 tasks
2. ✅ Run all tests and verify they pass
3. ✅ Update README with your deliverable links
4. ✅ Commit all changes with clear messages
5. ✅ Push to your forked repository

### PR Description Template

Use the [PR Template](.github/pull_request_template.md) provided. Make sure to:

- Fill out the checklist
- Add links to your deliverables
- Write a thoughtful reflection
- Attach screenshots
- Test your own submission

### PR Best Practices

1. **Clear Title**
   ```
   ✅ "Phase 0 Submission: [Your Name]"
   ❌ "done"
   ```

2. **Detailed Description**
   - Explain what you did
   - Describe any challenges
   - Show what you learned

3. **Link to Requirements**
   - Tag videos with @instructor if needed
   - Reference specific assignment requirements
   - Include any external resources used

## Commenting Guidelines

### Good Comments

> "I noticed you used a CTE to organize your SELECT statement - great approach! For readability, you might consider adding a comment explaining what the CTE does."

> "This dbt test looks good! Have you considered adding a `relationships` test to verify the foreign key constraint?"

### Avoid These

> "This is wrong." ❌

> "Good job!" ❌ (Not actionable)

> "You need to fix everything." ❌ (Too vague)

## Asking Questions

### When Asking for Help

1. Describe what you're trying to do
2. Show what you've tried
3. Include relevant error messages
4. Share relevant code snippets

### Example Good Question

> "I'm trying to add a `not_null` test to my staging model but getting an error:
> 
> ```yaml
> tests:
>   - not_null  # Error here
> ```
> 
> I've verified the column exists and run `dbt test`. What am I missing?"

### Example Poor Question

> "dbt broken help pls" ❌

## Resolving Conflicts

If your PR has merge conflicts:

1. Pull the latest changes: `git pull origin main`
2. Resolve conflicts locally
3. Test that everything still works
4. Commit the resolved changes
5. Push again

## Getting Your PR Merged

A PR will be merged when:

- ✅ All required items in the checklist are completed
- ✅ All tests pass (`dbt test`, GE checkpoint)
- ✅ At least one peer has reviewed (if required)
- ✅ Feedback has been addressed
- ✅ Notebook runs successfully end-to-end

## Code of Conduct

- **Be Respectful**: We're all here to learn
- **Be Helpful**: Share knowledge and support peers
- **Be Professional**: Keep discussions constructive
- **Be Open**: Accept feedback graciously

Remember: The goal is learning, not perfection. Every expert was once a beginner.

Happy coding! 🚀

