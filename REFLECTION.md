\# Version Control Project Reflection



For this project, I created a GitHub repository and connected it to my local computer using Git. I created a main branch and then created separate branches for the header and footer features. I used the feature/header branch to add a header to the index.html file and the feature/footer branch to add a footer. I staged and committed the changes on each branch so that the work was saved separately.



The main challenge I had was creating and resolving a merge conflict. I first merged the footer branch into main. Then I tried to merge the header branch, which had a different footer change. Git showed a conflict in the index.html file. I opened the file in Notepad and saw the conflict markers. I removed the markers, kept the header and the footer version I wanted, saved the file, staged it, and committed the resolved version. I also used git status to make sure the working tree was clean after resolving the conflict.



The pull request process helped me understand how changes can be reviewed before they are merged. I created a review/main branch and opened a pull request from main into review/main. The pull request showed the commits and file changes in one place, which made it easier to review the work. This process helps with code quality because another person can look at the changes, leave comments, and approve or request changes before the code is accepted. I can see how this would be useful when several developers are working on the same project.

