# Welcome to the Gigit wiki!
#### Please use the following workflow when creating new branches
- base your branches from develop
- create your branch
- push to develop
- create a PR
- currently there are no rules for approvals, however Tom and I are the only collaborators on this project so we are the only ones who can merge code
- once code looks good merge to master
- github will then deploy automatically to heroku

#### Security updates
- dependabot will scan code base for any security vulnerabilities in our npm packages and prompt us to update those packages
- this should help us keep our app up to date