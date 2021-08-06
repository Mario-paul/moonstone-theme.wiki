# Local repo / Git structure
Because this project is setup so that the ./cinnamon folder is not in the root of the repo, but inside a Moonstone folder, we cannot have the project directly inside the ~/.themes folder locally. This is a problem because then we can't use the theme or test it on the fly as we edit (ctrl + alt + esc to reset cinnamon desktop). The local repo is therefore located in our ~/Projects folder, and we place a symbolic link of the Moonstone folder in the ~/.themes folder. The Cinnamon desktop only needs to read these files so it works out perfectly.

The reason for not putting the ./cinnamon folder on the root of the repo is simple: when downloading from github, the user gets a ./moonstone-theme folder that they then mv into the ~/.themes folder. This is will therefore display moonstone-theme in the Theme selector app instead of the official Moonstone name. moonstone-theme is just a descriptive name for the repo.

Another reason is that having the project inside a Moonstone folder makes it easier to just copy and paste it into the cinnamon-spices-themes repository, but it's honestly not important. It is mostly just so it's easier and consistent for the user to install using the manual readme instructions.

## Creating sym-links to local repo
[To create symbolic links](https://www.freecodecamp.org/news/symlink-tutorial-in-linux-how-to-create-and-remove-a-symbolic-link/) from the themes folder to the projects folder repo, run the following command:

`ln -s <path to the file/folder to be linked> <the path of the link to be created>`\
or\
`ln -s ~/Projects/cinnamon-themes-mario/moonstone-theme/Moonstone ~/.themes/Moonstone`
