- GIT
   - Git is an open-source, version control tool created in 2005 by developers working on the Linux operating system;
   - Git is a version control system that developers use all over the world. 
   - It helps you track different versions of your code and collaborate with other developers.
   - it is a version control system that you download onto your computer.
   - In order to check if you already have Git installed on your computer you can type the command git --version in the terminal.
- VERSION CONTROL
 
    - Version control allows you to keep track of your work and helps you to easily explore the changes you have made, be it data, coding scripts, notes, etc.
    - With version control software such as Git, version control is much smoother and easier to implement.
    - Using an online platform like Github to store your files means that you have an online back up of your work, which is beneficial for both you and your collaborators.

   - **BENEFITS**

    - Having a GitHub repo makes it easy for you to keep track of collaborative and personal projects - all files necessary for certain analyses can be held together and people can add in their code, graphs, etc.
    - You can review other people’s code, add comments to certain lines or the overall document, and suggest changes.
    - For collaborative projects, GitHub allows you to assign tasks to different users, making it clear who is responsible for which part of the analysis. 
    - You can also ask certain users to review your code. 
    - For personal projects, version control allows you to keep track of your work and easily navigate among the many versions of the files you create, whilst also maintaining an online backup.


- GITHUB
   - GitHub is a company founded in 2008 that makes tools which integrate with git.
   - GitHub is a product that allows you to host your Git projects on a remote server somewhere (or in other words, in the cloud).
   - GitHub is a code hosting platform for version control and collaboration. 
   - It lets you and others work together on projects from anywhere.
   - Register yourself to github -> (https://github.com/) .. connect to the world of developers.

- GIT INSTALLATION
   - Get 'git' intalled using -> (https://git-scm.com/) 
   - Below are some recommended installation instructions, to keep things simple. However, if you know what these options do, and want to change them to suit you, go ahead:
    
    1. For “Select Components”, check:
        - “Git Bash Here”
        - “Git GUI Here”
        - “Git LFS (Large File Support)”
        - “Associate .git* …”
        - “Associate .sh …”
    2. When prompted to choose the default editor, pick Notepad or if available, Notepad++ (a free graphical text editor designed for coding you can download here).
    3. For “Adjusting the name of the initial branch in new repositories”, select: “Override the default…” and write in “main”.
    4. For “Adjust your PATH environment”, select: “Git from the command line and also…”
    5. For “Choose HTTPS transport backend”, select: “Use the OpenSSL library”
    6. For “Configuring the line ending conversions”, select: “Checkout Windows-style,…”
    7. For “Choose the default behavior of git pull”, select: “Default (fast-forward or merge)”
    8. For “Choose a credential helper”, select: “Git Credential Manager Core”
    9. For “Configure the terminal emulator …”, select: “Use MinTTY …”
    10. For “Configure extra options”, select:
        - “Enable file system caching”

        For any configurations not listed here, select the default option.

GETTING STARTED WITH GIT
   - You need to do this step the first time you use git on a computer.
    - Setup your profile:

            Your name and email:

            git config --global user.name "yourGitHubUserName"
            git config --global user.email "yourGitHubEmail"

- WHAT IS A GIT REPOSITORY
   - The repository is the .git folder inside our project folder. It will track all the changes made to the files in our project and record that history over time.
   - The repository that we have on our computer is referred to as the local repository.
   - When we push (in other words upload) our local repository to one of code hosting services(here GitHub), then the repository that resides in these service in the cloud is referred to as the remote repository.
   - It is important to use a remote repository in order to be able to collaborate with other people as well as to backup our projects in case something happens to our laptop or computer.

   - ![repo](https://user-images.githubusercontent.com/29180114/118806491-c7325f00-b8c4-11eb-9987-ea2530dc0b6a.png)



