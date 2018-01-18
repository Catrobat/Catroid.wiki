### How to run static code analyzing tools (Checkstyle, PMD, Lint) locally?

There are gradle tasks to run every static code analyzing tool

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