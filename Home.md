### Pair Programmer Github URL

https://github.com/Madhukar1268/icp4/wiki

### Objective

To create simple android application

### Feature

Validate user login credentials and then select source and destination languages. Now input text in source language and it should be converted to destination language.

### Steps

1. create a new project in android studio using one of the given layouts.
2. Android studio will create manifest file by default. Any new java file created should be linked here.
3. Here I am using two java classes for business logic and two XML files for view part.
4. MainActivity.java file has the logic to validate user credentials. This file is linked to activity_main.xml for view part.
5. On valid credentials, redirect to another page using this code

      ![](https://github.com/gani938/ICP4/blob/master/documentation/redirect.PNG)

6. The java file for the redirected page is LanguageSelection.java and XML file is language_selection.
7. The view part has fields like source language, destination language, source text, destination text, and convert button.
8. On pressing the convert button, translateText() function will be called which uses language translation service api for converting text.

    ![](https://github.com/gani938/ICP4/blob/master/documentation/http.PNG)

9. Here we are using okhttp3 library. To import this library add it in the dependencies of gradle file.
               
    ![](https://github.com/gani938/ICP4/blob/master/documentation/gradle.PNG)


### Login Screens

![login](https://github.com/gani938/ICP4/blob/master/documentation/login.PNG)

![](https://github.com/gani938/ICP4/blob/master/documentation/login2.PNG)

### Language Translation Screens

![](https://github.com/gani938/ICP4/blob/master/documentation/translate.PNG)

![](https://github.com/gani938/ICP4/blob/master/documentation/translate2.PNG)






