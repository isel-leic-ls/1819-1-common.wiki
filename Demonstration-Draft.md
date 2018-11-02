## Phase 2 Demonstration ##

* Each group will have 12 minutes for the showcase.
* It is strongly recommended the creation of a script with all the commands to execute. 

## Steps ##
1. Clone the group repo to a new folder
1. Checkout the phase 2 tag (`0.2.*` tag)
1. Use gradle to clean and build the project
1. Use gradle to clean and build the project again
1. Run `OPTIONS` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the available commands
1. List all projects directly from the console. Ensure the application ends after showing an empty list
1. Start the application without any parameters and execute the following commands from inside the application
1. Create two projects: LS Project and AVE Project 
1. List all projects in `text/plain`
1. Create three issues in LS Project
1. Show the details of one issue in `text/html`, with the output sent to a file. Show file contents 
1. List all issues of project LS, using each one of the following formats:
    * `text/plain` - output directly to the console
    * `text/html` - output to a file and view it with a browser
1. Close one issue
1. Try to add a comment to this issue
1. Add two comments to one of the issues and one to the other
1. List all issues of project LS in text/plain:
    * sort by comments in ascending and descending order
    * with state closed
    * with state open, sorted by update in descending order
1. Add two labels to project LS and one to project AVE
1. Try to associate a label from project AVE to a issue in project LS
1. Associate two labels to an issue in project LS
1. Show the details of that issue in `text/plain`
1. Remove one label from that issue
1. Show the details of that issue in `text/plain`
1. Exit the application
