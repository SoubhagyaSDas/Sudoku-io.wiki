Two scripts and two log files were created for backend testing (following plan described on "Testing Plan" Wiki). These files can be found in the Sudoku-backend folder.

### Scripts

test.py: Unit and component testing of backend functionality using class attributes and functions from representations.py. Uses a provided 9x9 puzzle and "plays" through the game executing various moves and choices to test the backend. 

test4x4.py: Same as test.py but for a 4x4 puzzle. 

### Logs

backend-test-log.txt: Has all the output from a run of test.py and a run from test4x4.py

backend-unit-testing.txt: A partial file of outputs from test.py and descriptions to better explain the tests. This remains incomplete due to the decision from the customer/professor deeming this file unnecessary. Simply refer to backend-test-log.txt or the comments in test.py for more detail. 