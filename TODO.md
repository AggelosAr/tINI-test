

@consts  V2 const set to True
@consts set python path
for V2 coverage


python -m tini_test -v minimal --coverage --coverage-target src --coverage-store /tmp/coverages/tini_test/.coverage.run_MAIN
python -m tini_test --coverage-merge /tmp/coverages/tini_test/
python -m tini_test --coverage-generate-report --coverage-target src --coverage-store /tmp/coverages/tini_test/.coverage_merged

----


@test_mocking_as_context_manager_maintains_state_of_shared maybe implement

Maybe update how mocking class methods is handled.

Discard stdin/out for minimals?

add docstring to var

Maybe udate isolate to take a snapshot for true isolation




 python -m tini_test  --coverage --coverage-target /home/papaggalos/workspace/python_projects/tINI-test/src/tini_test/coverage/_coverage.py  --coverage-store /tmp/coverages/tini_test/.coverage.run_MAIN -t test_while_loop_with_else



 python -m tini_test --coverage-generate-report --coverage-target /home/papaggalos/workspace/python_projects/tINI-test/src/tini_test/coverage/_coverage.py --coverage-store /tmp/coverages/tini_test/.coverage.run_MAIN


PART OF NOT RELEASED VERSION

Exit with a non-zero code (e.g. 1) when at least 1 test fails or a test file fails to load. Currently tini_test always exits 0, so the GitHub workflow (.github/workflows/tests.yml) cannot detect test failures.


the test that fails because there was a refactor to the coverage graph handling

TODO workflow tests are failibng while local tests work . 
for now only 1 test should fail . 
TODO formatting on workflow tests for minimal is broken we get a pyramid .
Does this have to do with how github handles the test generation or is it a mistake ? I assume the former .

Maybe add the tests fails in the end as well for the minimal modes . Is this needed also in the normal mode>?
