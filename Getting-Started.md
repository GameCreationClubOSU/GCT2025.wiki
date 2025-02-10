This is a tutorial on setting up the local environment for contributing to the project. This will **not** include installation instructions for Godot. There are better sources for those. 

There are two main ways to setup the project. If you are planning to contribute using Git, then you'll want to [clone the repository](https://github.com/GameCreationClubOSU/GCT2025/wiki/Getting-Started#git-clone). If you are not planning to contribute with Git, then you may just [download a ZIP file](https://github.com/GameCreationClubOSU/GCT2025/wiki/Getting-Started#zip).

***

# Git Clone
This tutorial assumes you already have Git and Godot installed. Unless you're an experienced Git user, you'll need a GitHub account.

Depending on how you prefer to use Git, the process may vary slightly. This tutorial will cover the command line interface, GitHub Desktop, and VSCode's Git extension. If you understand Git well and don't need much help, here's a short summary:

1. Fork the repo to your own account.
1. Clone the fork to some folder.
1. Open Godot and import the folder.

## Forking
To start, you'll need to fork the repository. Open [the project's GitHub page](https://github.com/GameCreationClubOSU/GCT2025) and press Fork.

![Screenshot 2024-12-30 165111](https://github.com/user-attachments/assets/b2d5f1ae-6367-4b5d-a5c5-19eea8f29b0d)

Follow GitHub's instructions to fork the repository. This creates an independent copy of the repository. 
Press the Code button and then select HTTPS. Copy the URL shown, you'll need it in a bit.

![Screenshot 2024-12-30 165918](https://github.com/user-attachments/assets/3d0cb80d-5ce8-4fdb-8b09-3a192d3a1ec9)


## Command Line Interface (CLI)
This tutorial will assume you have some experience navigating with a terminal. If you do not, we recommend using GitHub Desktop.

Navigate your terminal to the folder where you would like to put the project. Type in
```
git clone [URL]
```
and replace [URL] with the URL that you copied in the previous section. Make sure to move the square brackets []. This will create a folder named GCT2025 with all the project files inside.

## GitHub Desktop
This section will assume you have GitHub Desktop installed and you've logged in to your GitHub account.

If you're starting up GitHub Desktop for the first time, there should be an option that looks like "Clone a repository" or something similar. If you already have a repo open, select File->Clone repository on the menu bar at the top.

From there, GitHub Desktop should display a list of all your repositories on GitHub. Find your fork of this project, select it, and then press Clone. If you do not find your fork in that list. Select URL instead and then paste the URL from the Forking section.

## Importing the Project
Once you have the repository cloned, open Godot and press the "Import" button at the top.

![image](https://github.com/user-attachments/assets/64ef9585-e675-4dbb-9dc7-792b9d4d241c)

Godot should open a window prompting you to open a file. Navigate that window to the project folder that you've just cloned and click "Select Current Folder."

![Screenshot 2024-12-30 163211](https://github.com/user-attachments/assets/f9d59310-c4ac-48fd-b5d9-b3bd47564665)

If you've done that correctly, the next window should display "Valid project found at path." Click "Import & Edit"

That should be all for the setup! Now, you may feel free to take a look around.

***

# ZIP
Open [the project's GitHub page](https://github.com/GameCreationClubOSU/GCT2025) and press Code. A menu should pop up with the last option being Download ZIP.

![Screenshot 2024-12-30 171748](https://github.com/user-attachments/assets/aac72be8-7cad-4ec1-a558-2a88c2950dc9)

Click Download ZIP and then save the file somewhere you can find it. This won't be the final destination of the project folder, Godot will unzip the file when importing.

Open Godot and press the "Import" button at the top.

![image](https://github.com/user-attachments/assets/64ef9585-e675-4dbb-9dc7-792b9d4d241c)

Navigate to and select the ZIP file that you've downloaded. If you've done that correctly, Godot should pop up with a window that looks like this:

![image](https://github.com/user-attachments/assets/a5ceb774-1fc3-47e7-8b20-ede702b64a26)

You may customize the project installation path if you'd like. Then, click Import & Edit

That should be all for the setup! Now, you may feel free to take a look around.