# Git Fundamentals

Git is a distributed version control system that records how a codebase evolves over time.

In practical terms it helps engineers:

- keep track of changes
- experiment safely using branches
- collaborate without overwriting each other’s work
- recover earlier versions when needed

Most people start by learning a few commands, but the real value of Git appears once you begin thinking about how history is structured and how changes are introduced into a project.

---

## Repository

A repository contains the full history of a project, including:

- the source code
- commit history
- branches
- tags

Every clone of the repository contains the full history, which is why Git is described as a distributed system.

---

## Commits

A commit represents a snapshot of the project at a particular point in time.

Each commit includes:

- the changes themselves
- the author
- a timestamp
- a commit message explaining the change

Over time, commit history becomes the story of how the codebase evolved.