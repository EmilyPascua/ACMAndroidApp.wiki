Here's a step by step guide for setting up Git and GitHub on your computer.

We will be using GitHub to manage code for this project. Each one of you will have to install Git on your system of choice. Be it Windows or Linux.

### Step 1: Installing Git on your computer

To install Git on your system, click on the link: [Download Git](https://git-scm.com/download/win)

Git should start automatically downloading after clicking the link.

Once the download is completed, launch the “Git-2.20.2-64-bit.exe” executable. You will be prompted with the window bellow. Click Next to continue and agree to the terms.

[[/img/git-guide/license.png]]

You will then be prompted with a window where you can configure the installer so that it installs the components you need. Make sure your list matches the figure below. Then click Next.

[[/img/git-guide/git_bash_only.png]]

Note: Git Bash is recommended for non-Linux users as it offers a simple interface that bridges your local repository with your GitHub repository.

The following window asks to select the text editor you will like to associate with Git. Install with the default editor.

[[/img/git-guide/text_editor_select.png]]

Note: I’ll go over how to use Sublime Text 3 as the text editor at the end of the installation. 

In the next window, selecting the OpenSSL library is sufficient for the scope of this project. Click Next to continue the installation.

[[/img/git-guide/open_ssl.png]]

The following window prompts for the configuration of the line ending conversions. You should select the recommended option. Since we are focusing on Windows, the first option is the best option. Click Next to continue.

[[/img/git-guide/windows_line_ending.png]]

For the terminal emulator, it is best to go with the default terminal. Click Next to continue.

[[/img/git-guide/default_terminal.png]]

In the extra options window, make sure to select the options as in in the figure below, then click install to continue the installation and finalizing the configuration.

[[/img/git-guide/extra_options.png]]

Once the installation is complete, click on finish and you’re done!

[[/img/git-guide/finish.png]]

Now, as I said earlier, I’m going to show you how to use Sublime Text 3 as your default editor with GitBash. If you haven’t already installed Sublime, use the following the link to download the executable: https://www.sublimetext.com/3. Then, install as needed.

Open GitBash. Once opened, use the following command to set your text editor:

git config --global core.editor "'C:/Program Files (x86)/sublime text 3/subl.exe' -w”
Note: The path may differ on you computer. Please make sure to change it accordingly. Also, this link offers other steps for specific editors: https://help.github.com/articles/associating-text-editors-with-git/

Once this is done, your default text editor will be set to your liking.

### Step 2: Creating a GitHub Account

The next step is to create a GitHub account. Use the following link to create a GitHub account if you don’t have one already: https://github.com/

Let's go over the repository creation.

On your GitHub homepage, when logged in, you will find a plus symbol with an arrow pointing down near the top right. Click on it and then navigate through the menu and select “New Repository”. You will then be prompted with the page below.

[[/img/git-guide/create_repository.png]]

For the purposes of the guide we will call the repository “Test”, but this is not a name that should be used. Be sure to have name of the repository match the name of the folder where your local repository is contained. If you wish to use an existing project as the repository, then name the GitHub repository with same name.

Once the repository is created on GitHub, we then want to create a local repository. If you haven’t already created the folder, create a folder with a name that matches the name of the GitHub repository you created. 

Note: Don’t create a new folder if you wish to use an existing project.

Open GitBash and “cd” into that folder and use the following commands circled below. 

[[/img/git-guide/local_repo_steps.png]]

Note: The folder name will vary, so be sure to change it accordingly.

Once completed, you are done!

### Step 3: Configure Git/GitBash

Now that Git is installed and your GitHub account is setup, we need to configure Git with your GitHub account. Thankfully, all we need to do is configure the email address and username. This is a simple step, but easy to ignore. To avoid any headaches, make sure to configure the email address and username. They must be exactly the same as in your GitHub account.

Open GitBash (or your terminal of preference) and use these commands:

git config --global user.email "you@example.com"

[[/img/git-guide/email_config.png]]

git config --global user.name "Your Name"

[[/img/git-guide/name_config.png]]

Note: The strings on each command are to be adjusted.


### Common commands for Git:

Note: Do not remove the ““ in these commands. Anything within <> are to be replaced with literal names/addresses


### Git configuration commands:

git config --global user.email “yourgithubemail” : sets the email for linking your GitHub

git config --global user.name “yourgithubusername” : sets the username for linking your GitHub

git config --list : displays the configuration of your Git


### Commands for initialization:

git init : initializes the current directory (folder) to a local Git repository

git add <filename> : stages the file name specified for adding

git add -A: stages all changes made to the local repository (use this command above all else)

git commit -m “commitmessage” : commits all changes staged for adding

git remote add origin <githubrepositoryhttpurl> : links your online repo (GitHub) to the local repo

git push -u origin <branchname> : pushes and creates an upstream to the GitHub repository


### Commands that can be used after initialization:

git pull : pulls the master branch from GitHub. Note: Will overwrite your local repository changes

git pull <branchname> : pulls from a specific branch

git status : displays all changes made

git add <filename> : stages the file name specified for adding

git add –A : stages all changes made to the local repository (use this command above all else)

git commit -m “commitmessage” : commits all changes staged for adding

git branch <branchname> : creates a new branch with name specified

git checkout <branchname> : switches the current branch to the branch specified

git checkout -b <branchname> : creates and switches the current branch to newly created branch

git branch -d <branchname> : deletes branch specified

git branch --list : displays all branches in the local repository

git push : pushes local repository to the master branch

git push origin <branchname> : pushes local repository to a specific branch