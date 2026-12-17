# System Architecture and Testing

## Architecture

- C++17 CLI application: sis-app
- PostgreSQL database: sis-db
- Private bridge network: sis-network
- Persistent named volume: sis-db-data
- Database connectivity: libpqxx
- Build system: CMake

Docker Compose is not used.

## Database Reliability

- Parameterized SQL queries
- Transaction management and rollback
- Student input validation
- Duplicate ID protection
- Exception handling
- Persistent logging

## Test Results

| Test | Result |
|---|---|
| Unit tests | 10/10 passed |
| Integration tests | 10/10 passed |
| CLI scenarios | 12/12 passed |
| ShellCheck | Passed |
| Transaction rollback | Passed |
| Database persistence | Passed |
| Ubuntu lifecycle tests | Passed |
| Docker Hub image execution | Passed |

## Verification Links

- [GitHub Actions](https://github.com/huseyinerennayir/sis-project/actions)
- [Docker Hub](https://hub.docker.com/r/huseyinerennayir/sis-project-app)
- [Automated Testing Issue](https://github.com/huseyinerennayir/sis-project/issues/20)
- [Final System Verification](https://github.com/huseyinerennayir/sis-project/issues/21)
