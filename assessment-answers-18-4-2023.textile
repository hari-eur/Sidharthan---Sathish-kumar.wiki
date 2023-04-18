Question 1:
1. Create a file in a new directory using vi editor and ensure the filename doesn't exist already
using shell commands.

Answer:
Create the new directory using the mkdir command.
Check if the file already exists in the directory using the test command. For example, to
check if a file named "newfile.txt" already exists in the "newdir" directory.

<img width="190" alt="image" src="https://user-images.githubusercontent.com/75293719/232695338-cd2f4aae-9d4f-4926-92fb-9071b534727a.png">


2.Get the Absolute path and relative path of the file you created

Answer
C:\Users\sidha~/Desktop/linux/newdir$ pwd
/home/vrlinux/Desktop/linux/newdir
C:\Users\sidha~/Desktop/linux/newdir$

3. Select a random file and do the following:
* Count the no. of lines, words in the file
* Display the list 10 lines of a file

step
clear: ls
wc newfile.txt
head newfile.txt


<img width="382" alt="image" src="https://user-images.githubusercontent.com/75293719/232777694-a803a41a-962f-47ae-b564-6d513dd60a6a.png">






