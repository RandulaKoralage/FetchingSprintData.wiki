The project structure for the project as follows.
The project has 2 parts.

**Part 1:**

This part can fetch all the sprints for a given Board Id (ViewID) and then per each sprint it gets, sprint report using Greenhopper API. Here we take a sprint report because it provides detailed data about punted issues, issues not completed, issues completed in another sprint, issues added during the sprint etc. The fields were filtered according to my personal requirement. As the output, two comma-separated text files saved in the root directory.

**Part 2:**

In this part, it also fetches all sprints for a given Board Id and the per each sprint, It gets completed details about stories. It gives 21 features of an issue (story, technical task, bug, or improvements). These features are saved in a TAB separated manner. These text files MUST open using Microsoft Excel or another suitable tool to remove commas and then save as a comma-separated .csv file
<a href="https://imgur.com/0H0QnsP"><img src="https://i.imgur.com/0H0QnsP.jpg" title="source: imgur.com" /></a>