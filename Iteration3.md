## Iteration 3 Plan

### Goal
Enhance user experience, security, and logging in the polls app while ensuring robust test coverage.

### Milestones
- **User Authentication and Logging:**
  - Implement login/logout functionality.
  - Log user actions (voting, login, logout) using the logging module.

- **UI Consistency:**
  - Redesign all pages to use a common base template for consistent UI.
  
- **Test Suite Expansion:**
  - Add test coverage for authentication and voting.
  - Organize tests into the `polls/tests/` directory with proper separation (e.g., `test_auth.py`, `test_voting.py`).

### Features
- Login/logout functionality with logging of important user actions.
- Redesign templates using a base template for better UI consistency and navigation.
- Comprehensive testing for authentication, vote recording, and logging features.

### Acceptance Criteria
- User authentication (login/logout) is functional, and actions are logged.
- The UI is consistent across all pages, with a unified design.
- Test coverage includes user authentication, vote recording, and logging, with all tests passing.
