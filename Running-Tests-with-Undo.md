Our tests can be run in "undo" mode in which the cases will be re-run with undo to stress test that all of the game mechanics work across a snapshot - restore cycle. This doc explains how to run the tests and debug them for development.

## Test Configuration
When put in undo mode, the test harness will run each case using the following sequence:

1. Set up game board for test scenario like normal
2. Take a manual snapshot of game state
3. Run the test case
4. Restore back to the snapshot
5. Re-run the test case

If an alternate case is provided, it will also do these steps:

6. Restore back to the snapshot
7. Run the alternate test case

## Enabling Undo Testing
Running tests with undo is extremely simple. Just set this flag to true `IntegrationHelper.js`:
