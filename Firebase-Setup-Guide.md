This guide should facilitate the setup of Firebase, which can be somewhat confusing the first time around.

We will be using Firebase to incorporate a database with our application

### Step 1: Creating A Firebase Account

Go to the Firebase webpage: https://firebase.google.com/

[[/img/fire-guide/firebase_homepage.png]]

Click on the get started link. You’ll be asked to sign in to your google account if you’re not already. Once you loggin, your Firebase account will be created.

### Step 2: Adding A Project

Click on the “Add project” link to create a new project.

You will then be prompted with a popup window asking to specify the project’s name and other details on a form.

[[/img/fire-guide/project_name.png]]

The projects name can be anything you like. Also, make sure to tick the options as shown on the image. Once you have completed the form, click on “Create project”.

Let the process finish and then click on “continue”. You will then be sent to the project overview page.

### Step 3: Adding Firebase to Your App

Once in the Firebase project overview, navigate to the circular Android icon, between the IOS and HTML icon, and follow the steps in the following page to add Firebase.

[[/img/fire-guide/project_overview.png]]

When assigning the  project package name (path to your java classes), make sure that the package name matches that of your local android app package name. Your package name should always start with a “com” and then follow with any other sub folders, separated by a “.”. This is always generated when creating a new app on Android Studio.

[[/img/fire-guide/register_app.png]]

Let’s assume the Test app has a project name of “com.example.test”. 

To get the SHA-1 certificate signature, copy and paste the following command onto your command prompt or terminal. Use “android” as the password.

Note: You need to have Java JDK installed on your computer in order to have this tool.

**Windows Users:**
**keytool -exportcert -list -v \**
**-alias androiddebugkey -keystore %USERPROFILE%\.android\debug.keystore**

**Linux Users:**
**keytool -exportcert -list -v \**
**-alias androiddebugkey -keystore ~/.android/debug.keystore**

Look for the SHA-1 certificate signature and copy it to the the form. Once, everything is filled, click “Register app”.

On the following page download the config file and add it to the app folder.

[[/img/fire-guide/json.png]]

Click “Next” once you have added the JSON file to your project.

Follow these steps to add Firebase to your Android app.

[[/img/fire-guide/add_firebase.png]]

There are two gradle files Android applications use to include dependencies. Make sure the project/root level gradle dependencies look like this:

[[/img/fire-guide/root_level_gradle.png]]

Also, make sure your app level gradle has the Firebase dependencies aswell:

[[/img/fire-guide/app_level_gradle.png]]

Note: Don’t forget include the pluggin at the bottom.

Now that you have included all the dependencies required for Firebase to work, click on the “Sync Now” link that appears when you modify the gradle.

[[/img/fire-guide/sync_now.png]]

You now have Firebase on your App!