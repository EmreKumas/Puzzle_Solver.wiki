## ***Most easy way***: 

You can install an IDE for example IntelliJ IDEA, Eclipse etc. and copy this code into a new created project file. And just hit the run button and the IDE will do everything for you.

But if you don't have or don't want to use an IDE, you can compile and execute Java files from command prompt.

## ***In Windows***:

1. The first thing you need to do is to compile .java files and get .class files. I already compiled and included .class files. But if you want yourself to compile it, maybe after editing, follow these steps.

2. Download and install the latest version of the [Java Platform, Standard Edition Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) JDK from this address. Note the installation directory for later—probably something like C:\Program Files\Java\jdkYOURVERSION\bin.

3. To make sure that Windows can find the Java compiler and interpreter:<br />

    * Select Start -> Computer -> System Properties -> Advanced system settings -> Environment Variables -> System variables -> PATH.

    * Prepend C:\Program Files\Java\jdkYOURVERSION\bin; to the beginning of the PATH variable.

    * Click OK three times.

4. Now, you can run this code in the command prompt to make sure you installed and configured it correctly.<br />
`javac -version`<br />
If you see something like this `javac 1.xxxxx`, you did it correctly.

5. Now, we need to go the correct folder. From the Command Prompt, navigate to the directory containing your .java files, say C:\files\, by typing the cd command:<br />
`cd C:\files\`<br />
An important thing to do is, put all the files (.java, .class, images(.jpg, .png)) into the same folder. When you run from the command prompt, it only looks the directory where .java and .class files are in.

6. After going into the folder, we can type the codes for java to compile .java files.<br />
`javac main.java`<br />
Note that, you need to compile all .java files.

7. After compiling, you can run the program by typing:<br />
`java main`

## ***In Linux***:

1. The first thing you need to do is to compile .java files and get .class files. I already compiled and included .class files. But if you want yourself to compile it, maybe after editing, follow these steps.

2. Firstly, you need to make sure jdk is installed. You can test it by typing this in the terminal:<br />
`javac -version`<br />
If you see something like this `javac 1.xxxxx`, you have it installed. If you see an error message, it means you don't have JDK. You can search it in the web to learn how to install JDK for your linux distribution.

3. After installing the JDK the remaining steps are the same as Windows. Follow the steps starting from 5th step.

## ***In MacOS***:

1. Believe it or not, it is not different to compile and execute JAVA files from Linux. You just need to make sure JDK is installed and follow the remaining steps.

------------------------------------------

I tried to simply explain how to compile and run JAVA files in most popular operating systems. If you don't understand or take any errors, visit the web and you will find tons of videos and pages explaining this process. Wish you luck!!!