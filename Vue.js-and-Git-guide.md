Vue.js guide
https://vuejs.org/v2/guide/

Vue.js styleguide
https://vuejs.org/v2/style-guide/

# Mac terminal guide
## Clone repository from GitHub
Open terminal and enter command (first time only)
`xcode-select —install`

Go to the desired location for saving the code files (in this case desktop)
`cd desktop`

Clone the repository from GitHub
`git clone  https://github.com/cmdmethods/website.git`

The code files are now locally saved on your Mac on your selected location and can be opened and edited in your desired code editor


## Open website in browser
If you want to run the code files in your browser, open terminal again and go to the location where you saved your code files, in this case
`cd website`
(Enter command ls to see your current location)

When you are located in the folder of your code files, enter the command (first time only)
`npm install`

Now enter the command
`npm run serve`

A port number wil now be shown, this can be entered in your browser’s url bar
localhost:portnumber


## Make separate branch
In terminal, enter the command 
`git branch ーlist`
To see current branches

Enter the command
`git checkout -b <new-branch>`
To make a new branch en switch to the newly made branch

Now you can edit the code files without editing the master branch

## Push branch to GitHub
When you want to upload your edited code to GitHub, be sure to check if you have the latest version of the code running by running git pull before you push the code
`git pull`

Now enter the command
`git add .`

Next, enter the command
`git commit -m “<Commit Message>”`

Lastly, enter the command
`git push`