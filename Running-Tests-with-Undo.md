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

https://github.com/SWU-Karabast/forceteki/blob/da204e839727a16ffcbd3455d327b89c7b103b18/test/helpers/IntegrationHelper.js#L19

## Debugging Undo Testing
Debugging undo tests can be tricky because failures will happen in the second call to the test case, so any breakpoints you set will be hit twice. An easy way around this is to add a breakpoint at the start of running the case the second time:

https://github.com/SWU-Karabast/forceteki/blob/da204e839727a16ffcbd3455d327b89c7b103b18/test/helpers/IntegrationHelper.js#L201

From there, if you're in VSCode you can set all relevant breakpoints to not trigger until after the above has been hit. That way you won't hit any of them until you're in the second pass of the test case.