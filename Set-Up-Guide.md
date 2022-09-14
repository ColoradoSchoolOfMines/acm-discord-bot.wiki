## Overview
This is guide on how to set up a working development environment for this project with Visual Studio Code. While this guide is primarily targeted towards those on Windows, tips for Debian/Ubuntu users will also be provided.

### Visual Studio Code
Visual Studio Code is a flexible IDE, well suited to being customized for each developer's needs. Install it from their website [here](https://code.visualstudio.com/).

> Debian/Ubuntu users should download the .deb file and then use `sudo apt install ./<file>.deb` to install it

Since we are going to be doing Python development, we need the Python extension pack, a collection of development and error detection tools that help us write good Python code. Once you have Visual Studio Code installed, open the extension tab on the left (`ctrl+shift+X`), and use the search bar to find and install Python by Microsoft.

### Git

Another tool we will be using heavily is Git, a near-universal version control tool that will allow us to collaborate and track changes made to our project. Install it [here](https://git-scm.com/downloads).

> Debian/Ubuntu users should have it already installed on their system. Use `git --version` to check if its installed and if not use `sudo apt update` and `sudo apt install git` to install it.

Select `Terminal>New Terminal` or use ``ctrl+shift+`
`` to open a terminal in Visual Studio Code. Use the following commands to set up git to sign commits with your email and name:

```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

> Windows users, for some reason Visual Studio Code often uses Powershell as its default profile. Powershell recognizes different commands from the Command Prompt, and will result in many commands in this guide to not work. To fix this, follow the below images to change the default profile to Command Prompt and restart the terminal:

<img src="https://i.imgur.com/6dGxpa2.png" width=800>
<img src="https://i.imgur.com/BG2xaE3.png" width=800>

### Cloning the Repository

Now open up the Source Control tab on the left of Visual Studio Code, or use `ctrl+shift+G`. Select `Clone Repository` and then `Clone from GitHub`. Search up this repository `ColoradoSchoolOfMines/acm-discord-bot` and clone it into a folder on your computer.

> I recommend cloning repositories into `Documents/GitHub`, as it keeps things organized and consistent with GitHub Desktop

### Python and Virtual Environments

### Your Own Discord Testing Bot

### The .env File

### Next Steps