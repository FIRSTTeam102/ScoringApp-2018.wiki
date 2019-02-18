# ToDo
- [ ] Remove temporary hackiness - 'data1' references in \routes\reports.js and \views\reports\teamintel.pug (no longer need historical views)
- [x] When the pit scouting data is being changed, repopulate the inputs/drop-down menus with old data
   - [x] Change scouting.js get pit to get the event key and then the pit data_
   - [x] Send the pit data to the view
   - [x] Update view to pre-populate the fields with the pit data
- [ ] Change link text(s) to [buttons] (or at least a link that looks like one e.g. add an underline or change the color) to demonstrate clickability
- [ ] Manual match schedule / scores - [[see details|Notes Manual match schedule scores]]
- [ ] Update pit scouting data in place (with prior values visible)
- [ ] Upload photos of robots during pit scouting (look this up) > may need Express Generator or Formidable 
   * [[https://www.w3schools.com]] ➞ uses Formidable
   * [[https://scotch.io/tutorials]] ➞ uses Express
- [ ] Improve data displays (D3.js?)
- [ ] Alliance selection process

# Code cleanup/documentation (un-bold when cleaned up, un-italicize when fully documented)
- [ ] _reports/ (view folder)_
   - [x] audit.js
   - [x] adminindex.js
      * */admin/generatedata necessary still? - yes until we have volumes of scouting data
   - [ ] _**allianceselection.js**_
   - [x] checkauthentication.js
   - [ ] _**current.js**_
   - [x] dashboard.js
   - [ ] _**externaldata.js**_
   - [x] Index.js
   - [x] Login.js
   - [ ] _**manualinput.js**_
   - [ ] _**reports.js**_
   - [ ] _**scouting.js**_
   - [ ] _**scoutingpairs.js**_
   - [ ] _**teammembers.js**_
- [x] Change all getCurrent stuff to just use req.event.key and req.event.name

# Feedback
* “What did you change?” option for pit scouting
* TBA - Statuses data
* Past matches & upcoming matches for each team should be in the same place
* Colors of buttons are not clear
* (Idea) Let users view data from previous years; save color palettes and logo from old years for viewability

---

Example formatting
- [ ] Not yet done
- [x] Done
