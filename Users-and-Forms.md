# Users and Forms
## User units
The highest unit is a community or Mosque. It will be represented by a house icon. 
The Mosque has the following units 
* an administrative unit, represented by the counsel members, 
* prayer unit represented by the imam and the praying community, 
* teaching unit represented by the teachers and the students, 
* accounting unit which is responsible for the financial affairs and a 
* funerals unit responsible for the deceased members.

We need to define the processes and functionalities as well as the UI forms for each of these units in order to build a preliminary version of the application.

## Forms
For each of the above units we define an icon in the main form. On double click, a form about the unit should appear. The forms should include the following elements.
One defines abstract classes to encapsulate the typical information like
* Unit
    * Unit name, location, facility and address, general information
* Member
    * Name, Surname, Adress, Phone Number, Email, Profession, Role(Responsibility), Age, Date of membership
* Activity
    * Name, location, Members, Schedule

Based on these abstract classes one defines the base classes, which will be used in the following UI forms

1. Mosque form
 * Should have general information about units.
2. Counsel unit form
 * Counsel members
 * Activities: Meetings and decisions
3. Prayer Form
  * Schedule: Daily prayer times, special days calendar
  * Activities: Daily and Friday prayers, sermons(compose, preview, archive) and announcements
3. School Form
  * Members: Teachers and tudents
  * Activities: Teaching, testing, evaluation, reporting, presentations
  * School
    * Teachers, classes, Timetables
  * Teachers and students
    * Member ID, Lessons, Schedule, Classes, 
  * Lessons
    * Lesson ID, Teachers, Students, Class  