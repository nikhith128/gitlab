Git Tags
Git Tags are used to mark important commits in a Git repository, especially software releases.
1. What is a Git Tag?

A Git Tag is a reference that points to a specific commit in Git history.

It helps developers identify important versions of a project.

Example:

v1.0 – First release
v1.1 – Minor update
v2.0 – Major release
2. Why do we use Git Tags?
To mark important commits.
To identify software releases.
To maintain version history.
To find a particular release easily.
To help teams manage project versions.
3. Types of Git Tags
A. Lightweight Tag

A simple name pointing to a commit.

bash
git tag v1.0

B. Annotated Tag

Stores additional information, such as the tagger, date and message.

bash
git tag -a v1.0 -m "First release"


Note: Annotated tags are generally recommended for official releases.

4. Important Git Tag Commands
Command	Description
git tag	List all tags
git tag v1.0	Create a lightweight tag
git tag -a v1.0 -m "First release"	Create an annotated tag
git show v1.0	View tag details
git push origin v1.0	Push a specific tag
git push origin --tags	Push all local tags
git tag -d v1.0	Delete a local tag
git checkout v1.0	Check out the tagged commit (detached HEAD)
5. Practical Example

Suppose we are developing a Student Management System.

Step 1: Create project
bash
mkdir StudentManagement
cd StudentManagement
git init

Step 2: Create a file and commit
bash
echo "Student Management System" > README.md
git add .
git commit -m "Initial project setup"

Step 3: Create the first release tag
bash
git tag -a v1.0 -m "First release"

Step 4: List available tags
bash
git tag


Output:

text
v1.0

Step 5: View tag information
bash
git show v1.0

Step 6: Create a second release

After adding new features and committing them:

bash
git tag -a v2.0 -m "Second release"

Step 7: Push tags to GitHub
bash
git push origin v1.0


Or push all tags:

bash
git push origin --tags

6. Difference Between Commit, Branch and Tag
Git Feature	Purpose
Commit	Saves a snapshot of changes
Branch	Provides a separate line of development
Tag	Marks an important commit
7. Real-World Use Case

Imagine a company releases an application.

Version v1.0: Login and registration.
Version v1.1: Bug fixes.
Version v2.0: Payment integration.

Developers use Git Tags to identify the exact commits associated with each release.

8. Important Points to Remember
A tag points to a specific commit.
Tags do not automatically move when new commits are created.
Lightweight and annotated tags are the two main tag types.
Annotated tags are preferred for official releases.
Tags must be pushed separately to share them with a remote repository.
9. Conclusion

Git Tags help developers mark important commits and manage software releases. They make it easier to identify and track different versions of a project.
