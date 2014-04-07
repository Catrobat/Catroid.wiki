Cloning and Building
======================



Android Studio Setup
====================
1. Launch Android Studio  
2. Click on Import Project 
3. Select the Catroid source code folder  
4. Click Ok  
5. Wait until the gradle setup is finished 

![ImportProject](https://raw.github.com/wiki/Catrobat/Catroid/Installation-Instructions/ImportProjectInAndroidStudioSequence.png)

6. (Optional) Add Git root to enable VCS under Android Studio (*Settings -> VCS -> Add Root*)  

![ImportProject](https://raw.github.com/wiki/Catrobat/Catroid/Installation-Instructions/AddGitRootInAndroidStudioSequence.png)


Android Studio Setup
====================
TODO:


Intellij Setup
====================
TODO:


Eclipse Setup
====================
TODO:

Running single tests in Android Studio
--------------------------------------
1. Right-click on the test-class you want to run
2. Choose *Run-\>[YourTestClass]*

![RunClass](https://raw.github.com/wiki/Catrobat/Catroid/Installation-Instructions/RunSingleClassTest-1.png)

Problems
========
Android Studio Specific Problems
--------------------------------
### Wrong instrumentation runner when running a single test class
`Unable to find instrumentation info for: ComponentInto{org.catrobat.catroid.test/android.test.InstrumentationTestRunner}`
If you get the above error follow these steps:

1. Edit the Run Configuration of your test  
![EditRunConfig](https://raw.github.com/wiki/Catrobat/Catroid/Installation-Instructions/AddTestRunnerToConfig-1.png)
2. Make sure the instrumentation runner is set to `pl.polidea.instrumentation.PolideaInstrumentationTestRunner`  
![EditRunConfig](https://raw.github.com/wiki/Catrobat/Catroid/Installation-Instructions/AddTestRunnerToConfig-2.png)
3. Run again  
![RunClass](https://raw.github.com/wiki/Catrobat/Catroid/Installation-Instructions/RunSingleClassTest-2.png)
