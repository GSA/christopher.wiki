## If you have an Open Source project and you want continuous scanning...

1. Place code into GitHub.com 
* Lock the master branch to allow for permissions and commit/PR access
* Update all documentation following GSA's Open Source Policy - include README, LICENSE, CONTRIBUTING, and Code of Conduct
* Add integration status in README once integrations are in place

2. Use GitHub account to setup CircleCI integration
* Follow CircleCI instructions for setting up test and automation
* Consider what goes in .config file in .circleCI folder (more on this later)
* Add linters and other tests based on coding language

3. Use CodeClimate to setup continuous scans

4. Test setup by pushing commits and checking the scans - fix where necessary