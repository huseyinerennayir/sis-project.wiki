# Week 1 - Project Setup and Planning

## Checkpoint

December 2, 2026

## Objectives

- Set up the development environment.
- Initialize the GitHub repository and project structure.
- Establish the Git branching strategy.
- Prepare initial project documentation.
- Create the initial Dockerfile and Bash scripts.

## Completed Tasks

- Configured the Ubuntu 24.04 development environment.
- Installed G++, CMake, Git, libpqxx and ShellCheck.
- Created main, develop and feature branches.
- Created the GitHub Project Board and Week 1 milestone.
- Initialized src/, include/, scripts/ and tests/ directories.
- Created the initial C++17 application and CMake configuration.
- Updated README.md and .gitignore.
- Created the initial Dockerfile.
- Implemented initial start.sh and stop.sh scripts.

## Testing Results

| Test | Result |
|---|---|
| C++ compilation | PASSED |
| C++ application execution | PASSED |
| Docker image build | PASSED |
| Docker container execution | PASSED |
| start.sh execution | PASSED |
| stop.sh without an existing container | PASSED |
| ShellCheck validation | PASSED (exit code 0) |

## GitHub Activity

| Metric | Week 1 Target | Achieved |
|---|---:|---:|
| Meaningful commits | 5+ | 7 |
| Meaningful issues | 3+ | 3 |
| Pull requests | 2+ | 2 |
| Self-reviews | - | 2 |
| Merged pull requests | - | 2 |

## Completed Issues

- #1 - Set up development environment
- #3 - Initialize project structure and documentation
- #4 - Create initial Dockerfile and Bash scripts

## Pull Requests

- #5 - Initialize project structure and C++ build system
- #6 - Add initial Dockerfile and Bash orchestration scripts

Both pull requests were self-reviewed and merged into the develop branch.

## Challenges and Solutions

- Duplicate README content was identified during self-review and corrected.
- Bash scripts were validated using ShellCheck.
- Docker build and execution were verified locally.

## Week 2 Plan

- Configure the PostgreSQL container.
- Create a private Docker network.
- Configure persistent database volumes.
- Implement database readiness checks.
- Improve Bash orchestration and cleanup mechanisms.
- Implement container status checks.
- Prepare environment variable configuration.
- Publish the initial application image to Docker Hub.

## Current Status

The initial project infrastructure is implemented.

Database integration, CRUD operations, cleanup traps,
running-container stop tests and automated application
tests have not yet been completed.