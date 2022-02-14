
# FAQ Developers

## I created a PR and want to get it reviewed, what should I do?
   - Please leave a comment with your PR at the referring Jira ticket and ask for a review.

## I wrote a comment on the Jira ticket but nobody reviewed my ticket yet, what should I do?
  - Sometimes it can take a few days for one of our members with writing access to see the comment, please be patient and do not ping any members in the comments. 

## The testrun on Jenkins says some tests fail, even tho they work locally, what should I do? 
  - If any tests fail please:
    - make sure that you really did not change any code which could be related to the issue
    - make sure that they pass locally(always)
    - write the failing tests into the PR so the reviewer can take a closer look into it

## I want to start as an contributor in the Project, what should I do?
  - Please take a look at [[First steps as a contributor]]

  
## How to run static code analyzing tools (Checkstyle, PMD, Lint) locally?
 - There are gradle tasks to run every static code analyzing tool 

    | Tool | Gradle task |
    | - | - |
    | Checkstyle | `checkstyle` |
    | PMD | `pmd` |
    | Lint | `lint` |
    | | |
    | All tools above at once | `check` |

    You can run all gradle tasks either in the

    * Terminal
    * e.g. `./gradlew checkstyle`
    * Android Studio
    * [<img src="https://user-images.githubusercontent.com/1794599/35117325-9aee4ef4-fc8e-11e7-8e80-ce8a5a18611c.png" height="256">](https://user-images.githubusercontent.com/1794599/35117325-9aee4ef4-fc8e-11e7-8e80-ce8a5a18611c.png)<br>
    The result can be found in the [_Gradle Console_](https://developer.android.com/studio/run/index.html#gradle-console).