
# How to Install Android Studio
* Get the official Integrated Development Environment (IDE) for Android app development.
  * [FTC Android Studio Download](https://developer.android.com/studio)
     * Click the Download button, then click the "I have read terms and conditions..." and click Download button.
     * Then click on the downloaded file and drag it to applications.
* Alternatively, watch the following video and follow the additional instructions listed below:
  * [FTC Tutorials: Android Studio Setup and Installation](https://youtu.be/uTjYo9w0TaY)
  * On the Android Studio launch window, click on Configure->Settings in the bottom right corner. Then go to the "Build, Execution, Deployment" on the left panel of the Settings window and click on the "Instant Run" on the left panel. Then uncheck the "Enable Instant Run..." check box to disable "Instant Run".

# How to Update Android Studios
  * Bring up Android Studios
  * Click on Configure->Check for Updates
  * Update and Restart

# How to Create a GitHub account
* Go the the following website for the instructions: [How to Create an Account on GitHub](https://www.wikihow.com/Create-an-Account-on-GitHub)
  * Got to [GitHub website](https://github.com)
  * Select a username that you would like to use for this account.
  * Select an email address.  I recommend you use your yourname@rocknrollrobots25.com email, but if you prefer you can use another email address, just remember which one.
  * Select a password (the password must contain at least one lowercase letter, one number, and seven characters)
  * Read the GitHub Terms of Usage and Privacy Policy and talk to your parents if you don't understand or have any questions
  * Press the "Create an account" button
  * Choose the personal plan: "Unlimited public repositories for free"
  * You do NOT need to click on the "Help me set up an organization next"
  * Click the Continue button
  * Answer the "How would you describe your level of programming experience?" question
  * Answer the "What do you plan to use GitHub for?" and select "Other" (you can select the other boxes also if they apply)
  * Answer the "Which is closest to how you would describe yourself" with "I'm a student"
  * Then press the Submit button
  * GitHub will send you an activation email (to the email you supplied earlier) with a link to activate the account.  Just click the URL link in the email that you receive
  * Congratulations! You should have successfully created your GitHub account!

# How to Setup SSH Keys
## Windows Users
Windows users will need to download git for windows prior to setting up ssh keys and cloning team software.
Download and install Git Bash [Download](https://gitforwindows.org/)

Note: The default settings for the installation are fine and should not be changed.
### How to Setup SSH keys
1. Open Git Bash
2. Paste the text below, substituting in your GitHub email address.
~~~
$ ssh-keygen -t ed25519 -C "your_email@example.com"
~~~
3. Press enter 3 times.
4. Copy contents of `/c/Users/<username>/.ssh/id_ed25519.pub`
5. Go to GitHub Settings->SSH and GPG Keys
6. Click on green "New SSH Key" button and fill out using the following:
~~~
Title: SSH Key
Key Type: Authentication Key
Body: copy/paste contents of `/c/Users/<username>/.ssh/id_ed25519.pub`
~~~
Additional documentation for [generating ssh keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

## Mac Users
Mac users can use the pre-installed terminal application
### How to Setup SSH keys
1. Open Terminal.
2. Paste the text below, substituting in your GitHub email address.
~~~
$ ssh-keygen -t ed25519 -C "your_email@example.com"
~~~
3. Press enter 3 times.
4. Copy contents of `/Users/<username>/.ssh/id_rsa.pub`
5. Go to GitHub Settings->SSH and GPG Keys
6. Click on green "New SSH Key" button and fill out using the following:
~~~
Title: SSH Key
Key Type: Authentication Key
Body: copy/paste contents of `/c/Users/<username>/.ssh/id_rsa.pub`
~~~
Additional documentation for [generating ssh keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

# How to Clone Team Software
The `git clone` command is used to create a copy of a specific repository or branch within a repository. We use the `git clone` command to obtain a development copy of our FTC team code.
1. Open Terminal or Git Bash.
2. Make FIRST directory.
~~~
$ mkdir ~/Desktop/FIRST
~~~
3. Change to the FIRST directory.
~~~
$ cd ~/Desktop/FIRST
~~~
4. Clone team software.
~~~
$ git clone git@github.com:RobotGirls/FtcRobotController.git
$ git clone git@github.com:RobotGirls/terkel.git
~~~
If you are on Team 25 run the following:
~~~
$ git clone git@github.com:RobotGirls/FTC-Team-25.git
~~~
If you are on Team 5218 run the following:
~~~
$ git clone git@github.com:RobotGirls/FTC-Team-5218.git
~~~

# How to Configure Initial Software
Upon a fresh clone of the `FtcRobotController`, `terkel`, and `FTC-Team` code you'll likely need to checkout a specific branch. We use the `git checkout` command to switch to an existing branch.
1. Open Terminal or Git Bash.
2. Change to the FIRST directory.
~~~
$ cd ~/Desktop/FIRST
~~~
3. Checkout specific branches depending on your team number

~~~
# For Team 25:
$ cd FtcRobotController/
$ git checkout master-25
~~~

~~~
# For Team 5218:
$ cd FtcRobotController/
$ git checkout master-5218
~~~
