# MyReadme
Some general info for setup

# Setting Up Ubuntu in a VM
- Installing VMware tools
Seems that while open-vm-tools is installed (after the fast install) it doesn't work very well. It can be made to work ok so you don't have to install the packaged version - check
https://www.itechlounge.net/2019/08/linux-copy-paste-not-working-between-vmware-workstation-host-and-debian-guest/
```
sudo apt-get autoremove open-vm-tools

sudo apt-get install open-vm-tools-desktop
```
From https://github.com/vmware/open-vm-tools/issues/54
```
sudo apt-get install --reinstall open-vm-tools-desktop
```
This gets the screen resizing working after install. Also, deselect/reselect shared folders and this enabled this function
- Install git
```
sudo apt-get install git
```
Install packages from Snap
- Gimp
- VS Code
```
sudo snap install --classic code
```
- Download Atom editor
```
sudo dpkg -i atom-amd64.deb
```
- Install Atom editor
```
sudo add-apt-repository ppa:webupd8team/atom
```
- Install Atom packages
- atom-beautify, react

## Installing Node and NPM
See https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
```
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
```
### Setting Up an Express Server
Set up a share from current project directory
```
var dir =  process.cwd();
console.log('PWDirectory...' + dir);
app.use('/current', express.static(dir + '/public'));
```
node ../../Node/expapp/app.js
PWDirectory.../home/andrew/React/react-node-es6-router
Working directory - /home/andrew/Node/expapp
Example app listening on port...8081
Directory.../home/andrew/Node/expapp

### Ubuntu network interface issues
If the network interface disappears from the GUI try
```
$ sudo nmcli networking off
$ sudo nmcli networking on
```
or better
```
sudo systemctl restart NetworkManager.service
```

# My useful git commands
Rename main branch
```
git branch -m master main
```
Check default branch name
```
git config --global init.defaultBranch main
```
Get status
```
git status
```
Add files to the index
```
git add -A
```
Record changes to the repository
```
git commit -m "message"
```
Send the changes to the master and sync
1) First set the remote using the github key
2) Push changes

```
git remote set-url origin https://REPLACE-WITH-TOKEN@github.com/REPLACE-WITH-USERNAME/REPLACE-REPO-NAME.git/
git push origin master
```
Create a new local branch "branch_name
```
git checkout -b *branch_name*
```
Restore to a previous known branch state. Prior to the reset (below) delete the node_modules. Then run npm install to rebuild npm environment.
```
git checkout branch_name
git reset --hard branch_name
```
What each commands do:
```
git checkout . - Removes Unstaged Tracked files ONLY [Type 2]
git clean -f - Removes Unstaged UnTracked files ONLY [Type 3]
git reset --hard - Removes Staged Tracked and UnStaged Tracked files ONLY[Type 1, Type 2]
git stash -u - Removes all changes [Type 1, Type 2, Type 3]
```
Download and create a local branch
```
git clone https://github.com/notgoodwithpowertools/react-node-template.git react-node-template
```
or, clone a specific branch
```
git clone --branch <branchname> <remote-repo-url>
```
Create a new repo and upload local environment
- Go to Github and create new repo
```
git init
git remote -v (view origin and remote)
git remote add origin https://github.com/notgoodwithpowertools/repo name.git
git checkout -b new_branch_name
git push origin new_branch_name
```
If you’re working out of another branch locally, you can either merge to master before pushing, or specify that you want to push your local branch to a remote master. 

## Create new local branch for a new feature/function in Git
1. Update your base branch
Ensure you branch off the most recent code from your main development line.Switch back to your production or main branch:bashgit checkout main
Use code with caution.Download the latest changes from your remote repository
```bash
git pull origin main
```
2. Create and switch to your new feature branch
Pick a clear, descriptive name reflecting the new function (e.g., feature/login-validation).The Modern Way (Git 2.23+): Use git switch with the -c (create) flag.
```bash
git switch -c feature/your-new-function
```
The Traditional Way: Use git checkout with the -b flag
```bash
git checkout -b feature/your-new-function
```
Both operations simultaneously create the local branch pointer and move your active working directory (HEAD) into it.
3. Verify your active branch
Confirm that Git correctly moved you over to your isolated space before writing your function.
```bash
git branch
```
Your active branch will be highlighted with an asterisk (*) next to it.
4. Push and track your new branch (Optional)
When you are ready to back up your code online or open a pull request, publish it to your remote workspace.
```bash
git push -u origin feature/your-new-function
```
The -u (or --set-upstream) flag links your local branch with the remote host. For future updates, typing a simple git push will suffice.

### or use a new branch approach. When to use what ...
Experimental - Use a branch for local, temporary safety nets while you are actively hacking on code.Use a tag for historical milestones that you want to preserve forever and never intend to change (e.g., v2.4.0-stable).

Step 1: Create a Bookmark (Backup Branch)Switch to main code: Go to your stable main branch using the Git Documentation (main or master).Make a bookmark branch: Run ``git checkout -b backup-before-refactor`` to save an exact copy of your current working state.Create your work branch: From that same safe spot, branch out again for your actual edits: ``git checkout -b my-refactor-work``.
Step 2: Do the Refactor WorkChange code: Edit your files safely on the my-refactor-work branch.Save small steps: Run ``git add . ``and ``git commit -m "Progress during refactor"`` often so you have micro-checkpoints.
Step 3: Restore if the Refactor Fails
Throw away changes: If your refactor fails and you want to completely wipe out the experimental work and go back to your bookmark, switch back to your backup or main branch.Reset hard: Force your working folder back to the clean bookmark state using ``git checkout backup-before-refactor`` or restart your work branch from it.

## Branch Backup and Merge
``
git branch backup/accreditation-phase1-pre-changes-dec-mmerge feature/accreditation-phase1
``
# Using Heroku
- Install Heroku Toolbelt - Download toolbelt [toolbelt.heroku.com](http://toolbelt.heroku.com) `$ wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
- Install package `heroku`
- To create an Heroku system simply use ```Heroku create```
- To push code ```git push heroku master```
- To push a branch other than master use ```git push heroku ```*yourbranch*```:master```

- If you are recreating a git downloaded project add the heroku remote 
```heroku git:remote -a footy-tips-2```

# Generating a ssh file
```
ssh-keygen -t rsa -b 4096 -C 'email'

git remote set-url origin git@github.com:<Username>/<Project>.git
```
If it is set upfor SSH and you want to temporarily use http(s) use:
```
git push https://github.com/<userid>/<repository> master
```
It should ask you to authenticate

# Installing Node using NVM
Check out https://github.com/creationix/nvm#verify-installation
Option 1) Use wget
```
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash
```
Option 2) Use Curl - First install curl
```
sudo apt-get install curl

curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash
```
```
nvm install node
```
Or install a specific version...
```
andrew@andrew-virtual-machine:~$ nvm install 8.1.3
Downloading and installing node v8.1.3...
Downloading https://nodejs.org/dist/v8.1.3/node-v8.1.3-linux-x64.tar.xz...
######################################################################## 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v8.1.3 (npm v5.0.3)
Creating default alias: default -> 8.1.3 (-> v8.1.3)
andrew@andrew-virtual-machine:~$ npm --version
5.0.3
andrew@andrew-virtual-machine:~$ npm config get prefix
/home/andrew/.nvm/versions/node/v8.1.3
```
# Verify globally installed npm packages
```
npm list -g --depth=0
```

# Baseline App Framework
## Create React App
```
npx create-react-app <app_name>
```
### Install packages
```
npm install --save react react-dom redux react-redux redux-thunk react-router-dom moment

npm install --save firebase@4.12.1

npm install --save-dev redux-devtools-extension firebase-admin
```
To test
```
npm run start
```
### Firebase Hosting Config
```
npm install -g firebase-tools
```

For Firebase hosting, first initialize Firebase
```
firebase init
```
Select hosting
Directory is 'build'
To deploy
```
npm run build
firebase deploy
```
Config options
```
What do you want to use as your public directory? public
? Configure as a single-page app (rewrite all urls to /index.html)? Yes
? File public/index.html already exists. Overwrite? No
i  Skipping write of public/index.html

=== Hosting Setup

Your public directory is the folder (relative to your project directory) that
will contain Hosting assets to be uploaded with firebase deploy. If you
have a build process for your assets, use your build's output directory.

? What do you want to use as your public directory? build
? Configure as a single-page app (rewrite all urls to /index.html)? Yes
? File build/index.html already exists. Overwrite? No
i  Skipping write of build/index.html

i  Writing configuration info to firebase.json...
i  Writing project information to .firebaserc...

✔  Firebase initialization complete!
```

# If hot reloading doesn't work after install in fresh Ubuntu
```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```
https://github.com/webpack/docs/wiki/troubleshooting#not-enough-watchers

# Copy working files to backup using rsync
```
rsync -av --no-perms --no-owner --no-group --mkpath --exclude '*/node_modules' /home/andrew/Code/ /mnt/hgfs/andrew/Downloads/codebackup/U-2204-Code3-14-12-22
```

## Firebase Cloud Functions & CORS

Best most useful article I could find ...

https://haha.world/firebase-cors/

# Installing Java into Ubuntu
```
$ sudo apt install default-jre
openjdk version "17.0.10" 2024-01-16
OpenJDK Runtime Environment (build 17.0.10+7-Ubuntu-123.10.1)
OpenJDK 64-Bit Server VM (build 17.0.10+7-Ubuntu-123.10.1, mixed mode, sharing)
```
## Persisting the emulator state

But there is a simple solution to that problem. After adding some users you can export your emulator’s state via firebase emulators:export <export-directory>. So the next time you start your emulators, simply use firebase emulators:start --import <export-directory> and all your precious previous configuration is restored. Phew!

```firebase emulators:start --import <import-directory> --export-on-exit <export-directory>``` 

https://medium.com/@doaschdn/how-to-persist-your-data-with-firebase-emulators-567403a59394

# Getting Ubuntu sound working in Fusion VM
https://gitlab.freedesktop.org/pipewire/pipewire/-/wikis/Troubleshooting#stuttering-audio-in-virtual-machine
```
mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
cd ~/.config/wireplumber/wireplumber.conf.d
```
```
monitor.alsa.rules = [
  {
    matches = [
      # This matches the value of the 'node.name' property of the node.
      {
        node.name = "~alsa_output.*"
      }
    ]
    actions = {
      # Apply all the desired node specific settings here.
      update-props = {
        api.alsa.period-size   = 1024
        api.alsa.headroom      = 8192
      }
    }
  }
]
```

## Installing Ubuntu VM on ARM
# Linux VM Setup
- Enable folder sharing
```
sudo apt-get install open-vm-tools 
sudo apt-get install open-vm-tools-desktop
```
# Video config
Acceptable
Resolution 1920 x 1200 (16:10)
Refresh rate: 59.95 Hz
Scale: 100%

**Best**
Enable Retina full resolution
Select 3024x1868
Scale: 200%


# Get audio working
https://www.reddit.com/r/vmware/comments/1dq4t32/ubuntu_vm_on_vmware_fusion_pro_1352_having_issues/

Make sure to do the command line steps
```
systemctl --user stop pipewire.socket
systemctl --user stop pipewire.service
systemctl --user disable pipewire.socket
systemctl --user disable pipewire.service
systemctl --user mask pipewire
systemctl --user mask pipewire.socket
sudo apt install pulseaudio
systemctl --user unmask pulseaudio
systemctl --user unmask pulseaudio.socket
systemctl --user start pulseaudio.service
systemctl --user enable pulseaudio.service
```
Then check if PulseAudio is running
```
pactl info
```
Then reboot the system

# Install nvm and Node
# [Install VSCode 64bit ARM](https://code.visualstudio.com/docs/?dv=linuxarm64_deb)
- Setup Copilot
- sudo dpkg -i code_*.deb

# Install Git
$ sudo apt-get install git





