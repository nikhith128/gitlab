GIT TAGS – NOTES
1. What is a Git Tag?
A Git Tag is a label given to a specific commit in Git history. It is used to mark important points in a project's development, especially software releases.
Example: When a project is completed for the first time, we can create a tag called v1.0.
2. Why do we use Git Tags?
To mark important project versions.
To identify software releases.
To remember a specific commit.
To easily find previous release versions.
To help developers manage project versions.
3. Types of Git Tags
1. Lightweight Tag
A simple label that points to a commit.
Command:
bash
git tag v1.0

2. Annotated Tag
A tag containing additional information such as the tagger, date and message.
Command:
bash
git tag -a v1.0 -m "First release"

Annotated tags are generally preferred for official releases.
4. Important Git Tag Commands
Command
Purpose
git tag
Display all tags
git tag v1.0
Create a lightweight tag
git tag -a v1.0 -m "First release"
Create an annotated tag
git show v1.0
Display tag details
git push origin v1.0
Push a specific tag to GitHub
git push origin --tags
Push all local tags
git tag -d v1.0
Delete a local tag
5. Example Scenario
Suppose we are developing a Student Management System.
Project development:
Initial commit – Started the project.
Student registration – Added registration.
Student login – Added login.
Fee management – Added fee management.
After completing the first version, create a tag:
bash
git tag -a v1.0 -m "First release"

After adding more features, create another release:
bash
git tag -a v2.0 -m "Second release"

To view all tags:
bash
git tag

Output:
text
v1.0
v2.0

6. Difference Between Commit, Branch and Tag
Feature
Meaning
Commit
Saves changes in project history
Branch
Creates a separate line of development
Tag
Marks an important commit
7. Conclusion
Git Tags are used to mark important commits in a repository. They help developers identify, manage and track different software releases such as v1.0, v1.1 and v2.0.
