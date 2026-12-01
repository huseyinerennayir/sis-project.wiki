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

- Created GitHub and Docker Hub accounts using the official university email address.
- Verified the primary school email address on GitHub.
- Confirmed Docker Hub registration using the school email address.
- Configured the Ubuntu 24.04 development environment using Docker Desktop on macOS.
- Installed G++, CMake, Git, libpqxx and ShellCheck.
- Created main, develop and feature branches.
- Created the GitHub Project Board and Week 1 milestone.
- Initialized src/, include/, scripts/ and tests/ directories.
- Created the initial C++17 application and CMake configuration.
- Prepared README.md, LICENSE and .gitignore.
- Created the initial Dockerfile.
- Implemented initial start.sh and stop.sh scripts.
- Configured executable permissions for both Bash scripts.
- Completed two pull requests with self-review checklists.

## Development Environment

| Tool | Version |
|---|---|
| Ubuntu | 24.04.5 LTS |
| G++ | 13.3.0 |
| CMake | 3.28.3 |
| Git | 2.43.0 |
| libpqxx | 7.8.1 |
| libpq | 16.15 |
| ShellCheck | 0.9.0 |

## Testing Results

| Test | Result |
|---|---|
| C++ compilation in Ubuntu | PASSED |
| CMake configuration and build | PASSED |
| C++ application execution | PASSED (exit code 0) |
| Docker image build | PASSED |
| Docker container execution | PASSED (exit code 0) |
| start.sh execution | PASSED |
| Two consecutive start.sh executions | PASSED |
| stop.sh without an existing container | PASSED |
| stop.sh with a running test container | PASSED |
| Container removal verification | PASSED |
| Script executable permissions | VERIFIED |
| ShellCheck validation | PASSED (exit code 0) |

## GitHub Activity

| Metric | Week 1 Target | Achieved |
|---|---:|---:|
| Meaningful commits | 5+ | 7 |
| Meaningful issues | 3+ | 3 |
| Pull requests | 2+ | 2 |
| Self-reviews | - | 2 |
| Merged pull requests | - | 2 |

The initial commit and automatic merge commits are excluded from the meaningful commit count.

Issue #2 was a duplicate and is excluded from the meaningful issue count.

## Completed Issues

- #1 - Set up development environment
- #3 - Initialize project structure and documentation
- #4 - Create initial Dockerfile and Bash scripts

## Pull Requests

- #5 - Initialize project structure and C++ build system
- #6 - Add initial Dockerfile and Bash orchestration scripts

Both pull requests were self-reviewed and merged into the develop branch.

## Project Management

- Week 1 milestone: 100% complete.
- All five items assigned to the Week 1 milestone are closed.
- Completed tasks and pull requests are tracked in GitHub Projects.
- Feature branches were used for implementation.
- Development changes were integrated through pull requests.

## Challenges and Solutions

- Duplicate README content was identified during self-review and corrected in commit 98568e2.
- Bash scripts were validated using ShellCheck.
- Docker build and execution were verified locally.
- Docker Desktop was restarted when the Docker daemon was unavailable during the final verification.
- A temporary running container was used to verify that stop.sh correctly stops and removes the application container.

## Final Technical Verification - December 1, 2026

The following checks were performed before the Week 1 checkpoint:

- Verified the Ubuntu development environment and installed dependencies.
- Reviewed the local Git repository, branch structure and commit history.
- Confirmed that the Git working tree was clean.
- Reviewed README.md, LICENSE and .gitignore.
- Reviewed the C++ source code and CMake configuration.
- Successfully rebuilt and executed the C++ application in Ubuntu.
- Verified the Docker image build and container execution.
- Successfully executed start.sh twice consecutively.
- Verified stop.sh with and without a running container.
- Confirmed that the test container was removed.
- Repeated ShellCheck validation with exit code 0.

All Week 1 technical verification tests passed. No source code changes were required during this verification.

## Week 2 Plan

- Configure the official PostgreSQL container.
- Create a private Docker bridge network.
- Configure a named volume for persistent database storage.
- Implement database readiness checks using pg_isready.
- Improve Bash orchestration and cleanup mechanisms.
- Implement idempotent orchestration for the complete system.
- Implement container status checks.
- Prepare environment variable configuration and .env.example.
- Publish the initial application image to Docker Hub.

## Current Status

The Week 1 technical infrastructure is implemented and verified.

All Week 1 numerical GitHub activity targets have been achieved.

Database integration, CRUD operations, persistent volumes, private networking, cleanup traps, full-system idempotency and automated application tests remain planned for subsequent development stages.

The project is ready for the Week 1 technical checkpoint.