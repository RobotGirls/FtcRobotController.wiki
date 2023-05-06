
# How to Install JDK and Android Studio
* Get the official Integrated Development Environment (IDE) for Android app development.
  * [FTC Android Studio Download](https://developer.android.com/studio)
* Alternatively, watch the following video and follow the additional instructions listed below:
  * [FTC Tutorials: Android Studio Setup and Installation](https://youtu.be/uTjYo9w0TaY)
     * The Android Studio Install and Setup Guy talks too fast, so turn on closed-captioning (CC) and use the settings to change the speed to 0.75 or 0.5, so the guy talks slower
     * Go to the JDK Download site below: http://www.oracle.com/technetwork/java/javase/downloads/index.html
     * Select the JDK Platform (JDK) at the top, then it will ask you to click on the "Accept License Agreement check box under the Java SE Development Kit 10.0.2. Then click on the jdk-10.0.2_xxx, for your corresponding device.
     * Then go thru the installation process for JDK
     * Android Studio Download: https://developer.android.com/studio/index.html
     * Click the Download button, then click the "I have read terms and conditions..." and click Download button.
     * Then click on the downloaded file and drag it to applications.
* You must disable Android Studio Instant Run shown in Section 9.2 of the Android Studio Tutorial because it can cause difficult-to-troubleshoot problems with Android Studio.
  * On the Android Studio launch window, click on Configure->Settings in the bottom right corner. Then go to the "Build, Execution, Deployment" on the left panel of the Settings window and click on the "Instant Run" on the left panel. Then uncheck the "Enable Instant Run..." check box to disable "Instant Run".

# How to Update Android Studios
  * Bring up Android Studios
  * Click on Configure->Check for Updates
  * Update and Restart

# How to Create a GitHub account
* Go the the following website for the instructions: [How to Create an Account on GitHub](https://www.wikihow.com/Create-an-Account-on-GitHub)
  * Got to [GitHub website](https://github.com)
  * Select a username that you would like to use for this account. Make sure you write it down or remember it!!!
  * Select an email address.  I recommend you use your yourname@rocknrollrobots25.com email, but if you prefer you can use another email address, just remember which one. This email is important since it is the one that will receive your activation email with a link to activate the account, so don't pick an email that you cannot log into!!!
  * Select a password and make sure you remember it!  (the password must contain at least one lowercase letter, one number, and seven characters)
  * Read the GitHub Terms of Usage and Privacy Policy and talk to your parents if you don't understand or have any questions
  * Press the "Create an account" button
  * Choose the personal plan: "Unlimited public repositories for free"
  * You do NOT need to click on the "Help me set up an organization next"
  * Click the Continue button
  * Answer the "How would you describe your level of programming experience?" question
  * Answer the "What do you plan to use GitHub for?" and select "Other" (you can select the other boxes also if they apply)
  * Answer the "Which is closest to how you would describe yourself" with "I'm a student"
  * Then press the Submit button
  * GitHub will send you an activation email (to the email you supplied earlier) with a ink to activate the account.  Just click the URL link in the email that you receive
  * Congratulations! You should have successfully created your GitHub account!

# Clone Team Software in Terminal
## Windows Users
Download [git bash](https://gitforwindows.org/)

## Mac Users
Mac users can just use the terminal application

Setup ssh keys
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=windows

* Make FIRST directory
  * mkdir ~/Desktop/FIRST
* Change to the FIRST directory
  * cd ~/Desktop/FIRST
* Download team software
  * git clone git@github.com:RobotGirls/FtcRobotController.git
  * git clone git@github.com:RobotGirls/terkel.git
  * git@github.com:RobotGirls/FTC-Team-25.git
  * If you get the following message: "xcode-select: note: no developer tools were found at '/Applications/Xcode.app', requesting install."
  * Then either install xcode or download newer version of Git.
