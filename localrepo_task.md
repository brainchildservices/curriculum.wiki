- Create a new repository on GitHub. **To avoid errors, do not initialize the new repository with README, license, or gitignore files. You can add these files after your project has been pushed to GitHub.**
 
- Create a local git repository
 
   - When creating a new project on your local machine using git, you'll first create a new repository (or often, 'repo', for short).
 
            mnelson:Desktop mnelson$ cd ~/Desktop
            mnelson:Desktop mnelson$ mkdir myproject
            mnelson:Desktop mnelson$ cd myproject/

   - To initialize a git repository in the root of the folder, run the git init command:
 
            mnelson:myproject mnelson$ git init

   - Add a new file to the repo
    - Go ahead and add a new file to the project, using any text editor you like or running a touch command.
    - **New file should have the contents you have created in HT003APT and HT004Apt**
    - `touch newfile.txt` just creates and saves a blank file named newfile.

            mnelson:myproject mnelson$ touch newfile
            mnelson:myproject mnelson$ ls
            newfile