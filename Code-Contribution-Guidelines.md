Here are the code contribution guidelines for this repository:

# Getting Started
## Assigning a Task

The first step to contributing code is to know what it is to contribute! This comes from the issue board for this repository.  To start one of these tasks, assign it to yourself so that it appears within the "TO DO" column within your board for the current sprint. If the task is not currently on the board, but it is known that if must be done, then first create the task, and then assign it to yourself.

Now that the task is yours, it is time to officially start on the task. This is done simply by dragging the card from the "TO DO" column to the "IN PROGRESS" column. Ideally there should only be a single card per person in your "IN PROGRESS" box.
## Creating a New Branch

Next, on your machine go to/clone down the git repository where you will be making your changes. In this repository create a new branch using
```bash
git checkout -b <new-branch-name>
git push --set-upstream origin <new-branch-name>
```

Where new branch name follows a few conventions. First is deciding on the type of contribution you will be making:

    feature - Adding a new feature to the code, adding to what the code accomplishes
    bugfix - Fixing a portion of code that is not functioning correctly/as expected
    refactor - Refactoring a portion of existing code to improve readability, consistency, and maintainability
    documentation - Adding a non code change to the code base that adds or improves documentation of the code.
    style - Reformatting code (usually applying some sort of auto-formatter). Usually just whitespace changes. Not often used
    chore - Other forms of maintenance that must be done on the code base. A sort of catch-all for things that don't fit above.

Note: not everything is a feature. Feature is only for additional functionality to the execution of the code, not for any contribution. Pick what is appropriate.

Next is deciding on a name for the change that is being made. The name should be either:

- Identifier number of the linked issue card in the name

Or if no Jira card is available

- Succinct. More than 4 words is probably too much.
- Descriptive. Avoid not well known abbreviations, make it clear what you are accomplishing.
- `lower-snake-cased`. It is readable, and the hyphens go away in GitHub becoming spaces, creating a very nice looking pull request description.

Combine these 2 pieces together using a forward slash, to create a name in the form of type/your-branch-name. Ex: `bugfix/LL-789-radar-memory-leak`.

# Write Some Code

Now is time to write some code!
## Testing

If applicable follow Test Driven Development protocol: http://agiledata.org/essays/tdd.html

Testing should be done at the most applicable level. See <link here> for how to test
Style, Conventions, and Formatting

Refer to the coding standard pages for style, conventions, and formatting: <tbd coding standard>

**Make sure to test the changes you made specifically work and that the the main simulation still runs.**
## Committing

After writing some cohesive, contained piece of code as it own "mini task" of sorts, it is time to commit.

Commit Rules:

Commits should adhere to the following:

- Every commit should build

Format:
Eventually we will follow a simplified version of the Angular Commit Guidelines: https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines

# Documentation

Documentation should adhere to this guideline: http://faculty.cs.niu.edu/~mcmahon/CS241/c241man/node6.html

# Pull Requests

We follow the pull request process set up in git

If your PR is not ready to be merged but want it up for a read review then place WIP at the beginning of the pull request name, then remove when ready for final review
## Merging

We only accept fast-forward merges in our repositories. This ensures that the code that is in the PR is exactly what master will see, not a modified version of it. Delete the branch after the code is merged in. This means that you code on the branch may need to be rebased before it can be merged. See a tutorial for rebasing here: https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase Keep code rebased against master as much as possible so there aren't too many conflicts that need to be solved at once
