# codeception example tests for the internet.herokuapp.com

## preconditions
- installed Firefox
- installed Java Runtime Environment

## technology
- PHP
- Codeception
- Java
- Selenium Webdriver

## how to run
- clone/download the project to the root of your project (no subfolder). note: selenium and codeception is already part of the project
- run selenium (root): `java -jar selenium-server-standalone.jar`
- run the test (root): `php codecept.phar run tests/acceptance/ScenariosCest.php`


You can find the report file only if the test failed under /tests/_output (PNG + HTML). I prefer to see frequently reports in Jenkins, not in the project.

ScenariosCest.php is using Step and Page classes, you can find under /tests/_support/Step (or Page)

- test run < 7sec with Firefox