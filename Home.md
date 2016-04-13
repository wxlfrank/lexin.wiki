Welcome to the lexin wiki!

The projects are to build a norwegian dictionary app based on  Bokmålsordbok from http://lexin.udir.no/.

The project NorwegianDict is used to build a dictionary database by downloading words and their explanation, examples, formats etc, from the lexin website. The program is written in Java. The project itself is a maven project. You can compile it with the command "mvn clean package". This command will create a dict.jar file under the target folder. Use the command "java -jar dict.jar" to run the application. It will generate a database called "dict.db". Remember to have a initial word list under the folder where you have dict.jar. The list is used to search and fetch words from the lexin website. 

The project nordict is used to a build android app by using cordova. The project is written in HTML, Javascript (using Angular framework), CSS (using bootstrap framework). It uses the database built by the NorwegianDict Project. I have put the database onto internet and the app can download the database when you use it. You can compile and deploy the project with the command "cordova run --device android". Cordova projects can be used to create mobile application for different platforms, e.g., android, ios or windows mobile. But currently, I only test on andorid. It is possible to build a version for other platforms. 
