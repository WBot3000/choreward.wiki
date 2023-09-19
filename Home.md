Welcome to the Choreward Wiki!

## Project Overview

In order to maintain a household, there are lots of tasks that need to get done throughout the day. However, often times, these tasks get neglected. Sometimes, people get distracted and turn their attention to something else. Other times, people intentionally put off their duties, as they can often be a pain to do. And keeping track of everything that needs to get done can be messy. Choreward sets to solve these problems by giving people an incentive to do their chores. Choreward is a website where people can create a set of chores for a household. A household owner creates and manages a household, where they can add and remove users, create chores/tasks for those users, and create incentives for users. There are two types of chores. The first are list chores, which are simple tasks kept on a TODO list. The second type are object chores. These chores are tied to household objects (i.e. dishwasher, garbage bin, etc.) that can have various states (i.e. a garbage bin can be filling up, full, or needing a bag). For example, if a garbage bin is full, then the chore of “take out the trash” is automatically created. This keeps all trash bin-related chores connected in the same location, instead of needing several independent list chores to accomplish the same effect. Every time a user completes a chore, they are awarded points. Users can redeem these points for things like profile decoration and household owner-created incentives.

To successfully implement this project, there are several features that need to be dealt with. For starters, users need to be able to create groups (called households), which are used to group all the chores needed for a certain location together. They also need to be able to create chores (both the list chores and the object chores described above) that users can accomplish. After, the household owner needs to be able to invite other users to these groups. Finally, points must be awarded to users who do these chores, and these points must be redeemable for in-site items and out-of-site rewards (determined by the household owner). If these features are implemented, then the project will be considered a success. If we have extra time, then the ability to host competitions where people can compete to see who can do the most chores within a set time period might also be added.

## Roles
- Project Lead: Walker Bove
- Project Manager: Richard Kempinski
- Architect: Rongda Kang
- Frontend Developers: Rongda Kang
- Full-Stack Developers: Hantao Guo, Ruchita Paithankar
- AWS Manager: Rongda Kang
- DevOps lead: Ruchita Paithankar
- Test Lead: Hantao Guo
- UX Designer: Rongda Kang, Ruchita Paithankar

## Communications Plan

### Working team meetings
Working meetings (for brainstorming, pair-programming, debugging, prototyping, internal reviews of each other’s work, etc.) will be on Saturdays from 3:00 PM to 4:00 PM

### Issues meetings
If a team member has a problem with the project at any moment (either they are confused about what they should be doing, or they need help doing it), they can email the project lead (Walker Bove) for any advice, which he will respond to within 24-48 hours. If a team member has a problem with the group, they can contact the project manager (Richard Kempinski).

### Status meetings
Status meetings (for discussing progress with the Project Manager) will take place within the time period of Wednesdays from 6:30 PM to 9:00 PM.

## Timeline and Milestones
Current timeline. Subject to change.
As Agile is being used, we will be able to go back and forth between different development steps to accommodate project changes. However, the main focus of the weeks are listed below.
* Week 1: Gathering Requirements and Creating User Stories
* Week 2-3: Planning Architecture
* Week 4-5: Planning Design
* Week 6-10: Implementation
* Week 11-13: Validation and Verification
## Project Management:
- We use Jira to Manage our Project, Our Project Site is at (https://choreward.atlassian.net/)
- Moreover, we use Discord as our daily communication channel
- For the Production dev environment we use AWS as our service management tool.
## Risks
* The team has more experience with front-end development than with back-end development. Because of this, development on the back-end will be monitored more closely. Team members will dedicate a small portion of their working time to studying back-end technology.
* The team might end up porting the site to React Native if there is enough time. We will compare our current progress to the timeline, and if we are ahead at least two weeks, we will attempt the porting process, keeping a separate branch for the web app just in case the porting doesn't work out.
* The web app will need to store user data, some of which can be personal. Database functions should be contained in their own file, and each one should involve security measures when writing/retrieving data.
* The web app will also need to store data of children under 13 years of age, so the application must abide by COPPA (https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-312). The team will write up ample Terms and Conditions and a privacy policy, on top of performing data securing methods relevant to the previous bullet point every time they write a new database function.

## Assumptions
* Target users have a device that can access the internet.
* Every person within the household has their own device.
* All members of the household are allowed to make an account.