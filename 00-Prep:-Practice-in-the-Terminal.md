# **[The Command Line](https://ryanstutorials.net/linuxtutorial/commandline.php)**
***

## **1. What is it?**

A command line, or terminal, or even command prompt, is a text-based interface to a computer's operating system where users can enter commands by typing them on the keyboard and receive feedback in text form. It is an alternative way to interact with the system, distinct from the graphical user interface (GUI) commonly found on modern systems.

## **2. How does it work?**

The command line works by allowing users to enter text commands that are interpreted by the system's shell, which is a part of the operating system that defines how the terminal will behave and runs (or executes) commands for the user. The most common shell is called Bash, which stands for Bourne Again Shell. Users can also use keyboard shortcuts to make their interaction with the terminal more efficient.

## **3. How do I get to one?**

Opening a terminal depends on the operating system being used. 

On a Mac, the Terminal program can be found under Applications -> Utilities or by using the key combination 'command + space' to bring up Spotlight and then typing in Terminal. 

On Linux, the terminal can usually be found in Applications -> System or Applications -> Utilities, or by right-clicking on the desktop and selecting "Open in terminal." 

On Windows, an SSH client like Putty can be used to remotely log into another machine.

# **[Basic Navigation](https://ryanstutorials.net/linuxtutorial/navigation.php)**
***

The Linux directory system is a hierarchical structure that is similar to a tree. At the top of the tree is the root directory, which is denoted by a single forward slash (/). All other directories and files are located below the root directory in subdirectories.

To navigate the directory system, you need to understand the concept of paths. Whenever you refer to a file or directory in Linux, you are using a path to specify its location. There are two types of paths: **absolute** and **relative**.

Absolute paths specify the location of a file or directory in relation to the root directory. They always begin with a forward slash (/), such as /home/user/Documents.

Relative paths specify the location of a file or directory in relation to the current directory. They do not begin with a forward slash and are used when you want to specify a file or directory that is located in the current directory or a subdirectory, such as Documents/file.txt.

To navigate the directory system, you can use the cd command, which stands for "change directory". This command allows you to change your current directory to another directory.

To use the cd command, you need to specify the directory you want to change to. You can use either an absolute or relative path. For example, to change to the Documents directory located in your home directory, you can use the command cd /home/user/Documents or cd Documents if you are already in your home directory.

To see what files and directories are in your current directory, you can use the ls command, which stands for "list". This command lists the contents of the current directory. You can also specify a directory to list the contents of that directory instead. For example, to list the contents of the Documents directory located in your home directory, you can use the command ls /home/user/Documents or ls Documents if you are already in your home directory.

To make navigating the directory system easier, you can use shortcuts such as the tilde (~), which represents your home directory, and the dot (.), which represents the current directory. For example, if you want to change to the Documents directory in your home directory, you can use the command cd ~/Documents instead of cd /home/user/Documents.

Finally, the tab completion feature in the Linux command line can help you save time and avoid typos. When you start typing a path, you can hit the Tab key on your keyboard to have the system automatically complete the path for you. If there are multiple possibilities, hitting Tab again will show you a list of options to choose from.

# **[More About Files](https://ryanstutorials.net/linuxtutorial/aboutfiles.php)**
***

Files and directories are essential components of a Linux system. In Linux, everything is a file, which means that all objects on the system, including directories, devices, and even input and output streams, are treated as files. Each file is uniquely identified by its name and location within the system's directory structure.

Linux is an extensionless system, which means that file extensions are not used to determine the type of a file. Instead, Linux examines the contents of a file to identify its type. This means that files can be renamed or have their extensions changed without affecting their contents or type.

Linux is also case sensitive, so filenames are treated as distinct entities based on their case. This means that a file named "example.txt" is not the same as a file named "Example.txt" or "EXAMPLE.TXT".

Spaces in filenames are allowed in Linux, but they can cause problems when used on the command line. To avoid issues, filenames with spaces should be enclosed in quotes or escaped with a backslash. For example, a file named "my file.txt" can be referenced on the command line as "my\ file.txt" or "'my file.txt'".

Linux has a mechanism for hiding files and directories. Any file or directory whose name begins with a dot (.) is considered hidden and will not be displayed in the directory listing by default. This is often used for configuration files or other system files that should not be modified by the user.

To view hidden files, the "ls" command can be used with the "-a" option, which shows all files, including hidden ones. To hide a file, simply rename it with a dot (.) at the beginning of its name. To unhide a file, remove the dot (.) from the beginning of its name.

# **[Manual Pages](https://ryanstutorials.net/linuxtutorial/manual.php)**
***

The manual page in Linux is an essential resource that provides users with a comprehensive guide on every command available on their system. With the vast array of commands that the Linux command line offers, it can be difficult to remember every detail. However, the manual pages offer an easy-to-use resource that can inform users about all the great things they can do on the command line.

The manual pages consist of a set of pages that explain each command's specifics, including what it does, how to run it, and what command line arguments it accepts. Although some of the pages may be challenging to understand at first, they are fairly consistent in their structure. Once users get the hang of it, it becomes easier to navigate them.

To access the manual pages, users need to use the "man" command followed by the command they wish to look up. For instance, if users want to look up the manual page for the "ls" command, they would type "man ls" in the command line.

It is also possible to conduct a keyword search on the manual pages by using the "man -k" command. This can be helpful if users are unsure of the command they want to use but know what they want to achieve. However, conducting a keyword search may require several attempts since the search term may exist in multiple manual pages.

Users can also search within a particular manual page by pressing the forward slash key followed by the term they want to search for and hitting "enter." If the term appears multiple times, users may cycle through them by pressing the "n" button for next.

Being proficient at Linux entails knowing which command line options to use to modify the behavior of commands to suit users' needs. These options may have both a long hand and short hand version. For example, to list all directory entries, including hidden files, users can use the option "-a" or "--all." The long hand is simply a more human-readable form, while the short hand is easier to chain multiple options together.

In summary, the manual page in Linux is a crucial resource that offers a comprehensive guide on every command available on the system.


# **[File Manipulation](https://ryanstutorials.net/linuxtutorial/filemanipulation.php)**
***

## **1. How to make a directory or file?**

To create a directory named myDir, enter: mkdir myDir.

To create a blank file named myFile, enter: touch myFile.

## **2. How to remove a directory or file?**

To remove a directory named myDir, enter: rm -r myDir.

To remove a file named myFile, enter: rm myFile

## **3. How to rename a directory or file?**

To rename a directory named myDir to newDir, enter: mv myDir newDir

To rename a file named myFile to newFile, enter: mv myFile newFile

## **4. How to copy a directory or file?**

To copy a directory named myDir to newDir, enter: cp -r myDir newDir

To copy a file named myFile to newFile, enter: cp myFile newFile

# **[Cheat Sheet](https://ryanstutorials.net/linuxtutorial/cheatsheet.php)**
***

