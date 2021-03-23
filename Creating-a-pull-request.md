# FAQ
- **I am an external contributor and want my PR reviewed, what should I do?**
  - Please leave a comment with your PR at the referring Jira ticket and ask for a review.

# Before you create a pull request

- Run the Android Studio Formatter **on your changes only**. More information can be found [here](https://gist.github.com/robertpainsi/cb81b13b1008f6cf31f8)
- Use the Gradle task **check** to fix issues concerning your changes
- Use the [Android Studio code inspection tool](https://www.jetbrains.com/help/idea/2016.1/code-inspection.html) to fix issues concerning your changes
- Take a look at our [commit message guidelines](https://github.com/Catrobat/Catroid/wiki/Commit-Message-Guidelines) and [previous pull requests](https://github.com/Catrobat/Catroid/pulls?q=is%3Apr+is%3Aclosed) to see our conventions for commit messages and pull request titles. The most important things are:
  - the commit should be named after the ticket number in Jira (e.g. CATROID-509) and be followed by a few words that describe the changes 
  - Make sure that there is only 1 commit in the PR
  - The branch should be named according to the Jira ticket (e.g. CATROID-509)



# After creating a pull request
After creating, you can see your pull request on Github with some additional information.
### Conflicts
First off, check for any conflicts that may occur while merging your PR into our develop branch. This would look something like this;<br/>
![conflicting files](https://user-images.githubusercontent.com/37344900/112133790-56284100-8bcc-11eb-86d2-f96546b62618.png)<br/>
In this case, we can see that there is a conflict in `CategoryListFragment.java` which should be resolved.<br/>

If there are no conflicts or we fixed them, we continue by waiting for Jenkins to finish all checks!
### Checks beforehand
<br/>![Pull Request](https://user-images.githubusercontent.com/37344900/112129631-e57f2580-8bc7-11eb-9656-52c1c8b2eaca.png)<br/>
Don´t worry if any checks fail, just get into the **Details**. 
### Jenkins 
This should lead you to the Jenkinsrunner of your PR and look similar to this:<br/>
![Jenkins-landingpage](https://user-images.githubusercontent.com/37344900/112130988-5410b300-8bc9-11eb-8a4f-4f34601299b2.png)
<br/>
There are two things you should have a look at, before requesting a code review:
  - Static Analysis
  - Test Result
#### Static Analysis
Take a look at the Static Analysis and **Fix all warnings** on Jenkins so it looks like that:<br/>
 ![Static_Analysis_Jenkins](https://user-images.githubusercontent.com/37344900/112129820-195a4b00-8bc8-11eb-9208-8548b33f1ee7.png) <br/>
The static analysis tool basically checks your code against any coding standard issues and so on. So this does not report any functionality errors but this ensures that there is some structure in the written code.
You can open them, by clicking on the warnings link. Afterward, you can dig deeper into Checkstyle and PMD, which are your coding style issues. You can just follow the links to each issue.
#### Test Results
Make sure that there are no failing tests that are associated with your changes! **Fix failing tests** on your pull request and do not forget to squash any additional commits to one.<br/>
![testfails](https://user-images.githubusercontent.com/37344900/112133255-cedacd80-8bcb-11eb-9de7-1064c2670407.png)

#### Request code review

In order to get your PR quickly merged let a team member with [write access review your code](https://github.com/orgs/Catrobat/teams/catroid)
and join the [discussion](https://github.com/Catrobat/Catroid/pulls)<br/>
After the code review of a team member, your PR will be reviewed by the PO. If any changes are requested, please change them and redo the whole procedure. 

### **Repeat until merged**