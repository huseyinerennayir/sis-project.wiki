# Week 2 - Docker and Bash Orchestration

**Work Dates:** December 7–8, 2026
**Checkpoint:** December 9, 2026

## 1. Completed Tasks

- Configured PostgreSQL Docker infrastructure.
- Created a private bridge network and named volume.
- Implemented .env configuration.
- Automated database startup and readiness checks.
- Updated start.sh and stop.sh.
- Created status.sh.
- Implemented trap-based error handling.
- Published the application image to Docker Hub.
- Added ARM64 and AMD64 support.
- Updated README.md.

## 2. Bash Scripts

| Script | Purpose |
|---|---|
| db-setup.sh | Database infrastructure |
| wait-for-db.sh | Database readiness |
| start.sh | System startup |
| stop.sh | Safe system shutdown |
| status.sh | Resource monitoring |

## 3. Test Results

- [x] PostgreSQL startup
- [x] Database readiness and failure detection
- [x] Application startup
- [x] Container and network removal
- [x] Volume preservation
- [x] Repeated startup and shutdown
- [x] Trap-based error handling
- [x] All five scripts passed ShellCheck
- [x] ARM64 execution
- [x] AMD64 execution through emulation
- [x] Public Docker Hub access

## 4. Technical Decisions

- Named volumes provide persistent database storage.
- Bridge networks enable container communication.
- Environment files protect credentials from source control.
- pg_isready checks database readiness.
- Bash trap handles startup failures.
- Multi-platform images improve portability.

## 5. Docker Hub

https://hub.docker.com/r/huseyinerennayir/sis-project-app

- Tags: v0.2.0, latest
- Platforms: linux/amd64, linux/arm64

## 6. GitHub Activity

- 9 development commits
- 4 merged pull requests: #9, #10, #12, #14
- At least 3 confirmed self-reviews
- GitHub Projects and milestone tracking

## 7. Next Week

- C++ and PostgreSQL integration
- CRUD operations
- Transaction management
- Input validation and logging
- Unit and integration testing
- CI/CD
- Final documentation and release