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


You can find the report file for failed test under `/tests/_output` (PNG + HTML). frequently reports should be in jenkins. to see the steps in console, you can execute the test with `--debug`


- test run < 7sec with Firefox