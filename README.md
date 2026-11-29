# The Fog:QA  The Quality Assurance hub
A web application that tracks, creates, updates and organizes bug reports for Games

## What does it fix?
During game development, quality assurance teams can encounter hundreds or even thousands of bugs across different platforms, game versions, and development stages.

Without an organized reporting system, several problems can arise:
- Bug reports may be difficult to locate or track.
- Important information, such as reproduction steps, may be missing.
- Developers may struggle to prioritize critical issues.
- Testing teams may have difficulty communicating about individual reports.
- Project leads may lack an overview of testing progress.

The Fog: QA aims to address these challenges by providing a structured reporting system with centralized data storage and visual analytics.

## What does The Fog:QA do?
The Fog:QA Displays stats ranging from the past 30 days, such as Bug severity, Bug Status, Reports by game/platform, and resolved reports.
![Image of Dashboard](./Frontend/Screenshots/DashboardScSt.png)
The Fog:QA allows users to read updates, post updates only if the report is not marked as closed/resolved.
![Image of Comment Board](./Frontend/Screenshots/CommentScSt.png)
The Fog:QA allows users to create bug reports of their own, which will take their User ID and attribute the report to their account showing they reported the bug
![Image of Report Form](./Frontend/Screenshots/ReportFormScSt.png)
## How to run it
Currently to run it you will need to clone the repository, open two separate terminals - One in the frontend folder and one in the Backend folder, run the command 
`npm install` in both folders to install the required packages. and then you will be able to run `npm run dev` in both folders
to start the servers up and the webapp will be live.

## Future plans
In the future if time were not limited I would like to have this webapp hosted on my custom domain so companies will not have to clone the repository and install packages, instead you will be able to access the website from the custom domain.