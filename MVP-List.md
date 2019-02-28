### Description
An agile project management tool inspired by PivotalTracker

### Standard
#### 1. Hosting on Heroku

#### 2. Authentication (2 day)
- [x] Users can sign up
- [x] Users can sign in
- [x] Users can sign out
- [x] Users can use a demo login to test the app
- [ ] Users can't use certain features without logging in (creating projects & stories)
- [x] Adequate styling
- [x] Smooth, bug-free navigation
- [x] Adequate and appropriate seeds to demonstrate the feature

#### 3. Projects (1 day)
>##### Logged in users can...
- [ ] create projects
- [ ] view a list of their projects
- [ ] edit their project
- [ ] delete their project
---
- [ ] Adequate styling
- [ ] Smooth, bug-free navigation
- [ ] Adequate and appropriate seeds to demonstrate the feature

#### 4. Stories (2 days)
>##### Logged in users can...
- [ ] create a story, within a project, within a workflow.
  * Selectables:
    * status: [`Unstarted`, Started, Finished, Delivers, Rejects, Accepted]
    * story type: [`Feature`, Bug, Chore, Release]
    * points: [`Unestimated`, 0, 1, 2, 3]
  * Fillables:
    * description
- [ ] edit a story
- [ ] delete a story
---
- [ ] Adequate styling
- [ ] Smooth, bug-free navigation
- [ ] Adequate and appropriate seeds to demonstrate the feature

#### 5. Story Workflow (2 day)
>##### Logged in users can...
###### when story `unstarted`
- [ ] click `start` button on a story to change its status to `started`
###### when story `started`
- [ ] click `finish` button to change its status to `finished`
###### when story `finished`
- [ ] click `deliver` to change its status to `delivered`
###### when story `delivered`
- [ ] click `accept` or `reject` to change its status to one of the two
###### when story `rejected`
- [ ] click `restart` to change its status back to `started`
---
- [ ] Adequate styling
- [ ] Smooth, bug-free navigation
- [ ] Adequate and appropriate seeds to demonstrate the feature

#### 6. Drag & Drop Workflow (3 days)
>##### Logged in users can...
- [ ] drag and drop stories into another workflow section.
- [ ] drag and drop stories to change their order.
---
- [ ] Adequate styling
- [ ] Smooth, bug-free navigation
- [ ] Adequate and appropriate seeds to demonstrate the feature

#### 7. Production Readme