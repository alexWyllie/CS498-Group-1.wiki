Chosen scenario: Project 2. Test Changes Reporting
From the Project Ideas Page - Project 3: Make Jenkins report whether there are newly passing tests or newly failing tests based on historical information. On every run, Jenkins will only report on all the tests that pass and/or those that fail. The goal of this project is to use information from previous runs so that Jenkins can also report on which tests were passing before, but are now failing (or vice-versa).

User Stories and Prioritization
(Your stories should be sorted by their priority.
For example, all priority 1 stories need to be ranked top.
The order does not matter within the same priority.)
===============================
1: 
Title: Show report to User
Priority: 1
Units (Story Points): 2
Needs to be able to show the differences to the User.

2:
Title: Newly passing tests
Priority: 1
Units (Story Points): 3
Compare most recent test report with the previous test report and compile list of newly passing tests

3:
Title: Newly failing Tests
Priority: 1
Units (Story Points): 3
Compares and reports newly failing tests in a compiled list.

4:
Title: Store test reports for future access
Priority: 1
Units (Story Points): 1
After a test report is compiled, store it in a folder where it can be compared later. The report should be timestamped.

5:
Title: Retrieve previous test report
Priority: 1
Units (Story Points): 2
Should be able to find the most recent previous test report from the test reports folder.

6: 
Title: Compile stats on pass/fail
Priority: 2
Units (Story Points): 3
For each test, record how often it fails, or passes, and if it failed or passed most recently.

7:  
Title:  Sorting results.
Priority: 2
Units (Story Points): 5
 UI allows user to sort by a couple options such as how many times a test has previously failed or passed.

8:
Title: Add new tests to report
Priority: 2
Units (Story Points): 3
When new tests are added, they should be listed in the report without crashing anything.

9:
Title: Removed tests are not tracked
Priority: 2
Units (Story Points): 3
When a test is removed from testing, it should no longer be tracked.

10:
Title: GUI for Display 
Priority: 3
Units (Story Points): 90
Produces a GUI to display columns and rows of passing/failing tests with user options attached.

11:
Title: Sortable GUI columns
Priority: 3
Units (Story Points): 11
The GUI should have sortable columns

12:
Title: Report compiled automatically after most recent test run
Priority: 3
Units (Story Points): 2
Automagically compile report after immediately running tests


Iterations (Kept track of via Milestones and Issues marked User Stories
==========

Hours per Unit: 2
Hours per Week: 20-25

* Iteration 1:

** Week 1:

** Week 2:

* Iteration 2:

** Week 3:
Store test reports for future access (4)
Retrieve previous test report (5)

** Week 4:
Newly passing tests (2)
Newly Failing tests (3)
Display to User (1)

Iteration 3:

** Week 5:
Adding tests to report (8)
Removing tests no longer tracked (9)

** Week 6:
Test stats (6)
Automatic compile report (12)

Iteration 4:
Sorting results (7)
GUI (time permitting) (10)
GUI Column sorting (11)


Breaking the Most Complex User Story into at Least 3 Tasks
==========================================================

GUI (10)
Task A: Format window
Learn xml, make xml window, print xml.
Task B: Make columns
Build xml containers that display information vertically
Task C: Populate columns
Get xml to actually put stuff from a file into the columns
Task D: Make Buttons
Design the xml objects, place them appropriately, make them animate when pressed
Task E: Make Buttons work.
Get xml to do stuff when buttons are pressed/clicked

