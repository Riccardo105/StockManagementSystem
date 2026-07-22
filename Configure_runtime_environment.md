# How to configure the runtime environment.

## requirements:
 - java 21 (JDK 21) download at: https://www.oracle.com/java/technologies/downloads/#jdk21-linux
 - javaFx (version 21 or 24) download at: https://gluonhq.com/products/javafx/
 - environmental variables

### Running configuration 

after the successful installation of both jdk 21 and javafx you will head to Run-> Edit configuration.  
If not already present create a new "Application" configuration  
in the newly created Configuration: 
- set the JDK to Java 21 (if SDK 21 doesn't show up it must be added using the downloaded folder)
- set the -cp module to the "StockManagementSystem.main"

To set up javaFx the configuration must be pointed to the location of the downloaded javaFx folder, and the necessary modules must be loaded.

Inside the configuration window click on the "Modify options" drop down menu and select "Add WM options".

add the following string to the newly appeared VM options entry:  
--module-path "C:\Users\User\Downloads\openjfx-24.0.1_windows-x64_bin-sdk\javafx-sdk-24.0.1\lib" --add-modules javafx.controls

NOTE:  the path must not be directed to the folder itself. rather to its "lib" subfolder.  
NOTE: no fxml was used for this application thus the only module needed is controls.

### Environmental Variables

To connect to the database the DbConnection configuration loads the environmental variables from the .env file through the DOTENV library.  
The .env file is set to be ignored by git (.gitignore) to prevent sensible access information to be leaked.  
Therefore you will need to create a new .env file, placed at root level (outside any folder other than the project itself)

Within the .env file paste the following two variables (your own credentials would have to be set up on the DBMS, but for now you can use mine.)

DATABASE_URL=jdbc:mysql://mysql-f4995cb-stock-managment-system.d.aivencloud.com:23428/Stock_management_system?sslMode=REQUIRED&sslCa=C:\\Users\\User\\IdeaProjects\\StockManagmentSystem\\src\\main\\resources\\ca.pem&user=avnadmin&password=AVNS_xBidftEDKu1OE7aQroN  

TEST_DATABASE_URL=jdbc:mysql://mysql-f4995cb-stock-managment-system.d.aivencloud.com:23428/Test_Stock_management_system?sslMode=REQUIRED&sslCa=C:\\Users\\User\\IdeaProjects\\StockManagmentSystem\\src\\main\\resources\\ca.pem&user=avnadmin&password=AVNS_xBidftEDKu1OE7aQroN