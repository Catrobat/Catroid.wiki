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
  * [<img src="http://www.vogella.com/tutorials/AndroidTestingEspresso/img/xandroidstudiogradleview.png.pagespeed.ic.Bs7D2kMBzb.png" height="256">](http://www.vogella.com/tutorials/AndroidTestingEspresso/img/xandroidstudiogradleview.png.pagespeed.ic.Bs7D2kMBzb.png)<br>
The result can be found in the [_Gradle Console_](https://developer.android.com/studio/run/index.html#gradle-console).