This project is written in Java. Hence need to have java in your local machines.

* Set your local copy.
* Install required maven dependencies
## Setting Environment Details
Inside the src.main.java.ENUM package you can find 5 ENUM files. 

`AUTH_CREDENTIAL_ENUM` : This contains the username and password for JIRA account. First, replace the values with your credentials.

`PROJECTS_ENUM` : Add the list of project identifiers here. You can use any string as you wish, but make sure to use the same string in all other ENUMs as well.

`URL_ENUM` : This file contains the project identifier and the base URL. 

<a href="https://imgur.com/LGn5cIO"><img src="https://i.imgur.com/LGn5cIO.png" title="source: imgur.com" /></a>
<br><sup> You should add the base URL without the last forward slash (/)</sup>

`VIEW_ID_ENUM` : In each JIRA repository, you can find a Board Id, which is called the "Rapid View Id" in JIRA. This ENUM is to set the rapid view ids for each project.

<a href="https://imgur.com/mGYM8p5"><img src="https://i.imgur.com/mGYM8p5.png" title="source: imgur.com" /></a> <br> <sup> Rapid View ID (board id) (/)</sup>

`CUST_FIELD_ENUM` : This is a very important file. Usually, story point values are saved in custom fields so to extract story point values, you may know the custom field id for story points in a particular board. To know what is the custom field for story point, visit an issue in the board, then expand the issue, click on export button. 
<a href="https://imgur.com/dbEmc8E"><img src="https://i.imgur.com/dbEmc8E.png" title="source: imgur.com" /></a>

Simply click on XML and you'll see the XML view of the fields. From the custom field list, find the custom field named "Story Point" and get it's ID.

<a href="https://imgur.com/EpQlKeZ"><img src="https://i.imgur.com/EpQlKeZ.png" title="source: imgur.com" /></a>

## Main Method
You have 3 methods to select as your need. These 3 methods are already written and commented. 
### getAllSprintsOfABoard(viewId,author);

This method writes all sprints of a given board into a text file as a comma-separated text file.

### getAllSprintsWithIssueSummary(viewId,author);
This method writes two files, a sprint details file, and a summary of all issues. The summary of issues file only includes very few details about issues such as `projectID,sprintId,type,id,key,summary,priorityId,assignee,lengthOfInitialSP,lengthOfcurrentSP`

You can execute one of the above methods at once.

###  getFullIssueDetails(viewId,author);

This method gives full details about issues of all sprints of the project. The description of the issue can include tabs, new lines, and other characters. I have removed tabs and newlines before getting the description value. This may affect to the real structure of the description, but as I wanted to take it into a tab-separated text file, I removed tabs and newlines before writing into the file.

`String projectName = "AURORA"; //Enter the project name as given as in PROJECTS_ENUM`

`String username = AUTH_CREDENTIAL_ENUM.valueOf("UDER_NAME").getCredentials();`

`String password = AUTH_CREDENTIAL_ENUM.valueOf("PASSWORD").getCredentials();`

`String baseUr = URL_ENUM.valueOf(projectName).getUrl();`

`String viewId = VIEW_ID_ENUM.valueOf(projectName).getViewId();`

The only change you to do in Main class is the changing project name. Other data will set according to ENUM files.

`String projectName = "PROJECT_NAME"; //Enter the project name as given as in PROJECTS_ENUM`