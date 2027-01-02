# Bandit Level 2 → Level 3 – Document Explanation

## 1. Level Goal

The password for the next level (bandit3) is stored in a file named `--spaces in this filename--`, located in the home directory of bandit2. In this challenge, you will learn how to access and read a file whose name contains multiple spaces and begins with hyphens (`--`). Linux treats spaces as separators between command arguments, so you need to use quotation marks or escape characters to read the filename correctly.

## 2. Connect to the Server

Open your Kali Linux terminal and connect to the Bandit server using SSH:

    ssh bandit2@bandit.labs.overthewire.org -p 2220

## 3. List the Files

Use the `ls` command to display the files available in the home directory:

    ls

You will see a file named:

    --spaces in this filename--

## 4. Read the File

To read a filename containing spaces and starting with hyphens, use the `cat` command with `./` before the filename:

    cat ./--spaces\ in\ this\ filename--

Alternatively, use quotation marks:

    cat "./--spaces in this filename--"

## 5. Understand the Commands

- `ls` – Displays files and directories.
- `cd` – Changes the current directory.
- `cat` – Displays the contents of a file.
- `file` – Identifies the type of a file.
- `du` – Shows disk space usage.
- `find` – Searches for files and directories.

## 6. Result

After executing the correct `cat` command, the terminal displays the password stored inside the file. Copy this password because you will need it to log in to the next level, bandit3.

## 7. What You Learned

In this level, you learned how to handle filenames containing spaces and special characters in Linux. You also learned that quotation marks
, backslashes (`\`), and the `./` path prefix help Linux correctly interpret filenames when working with terminal commands.
<img width="1167" height="481" alt="Screenshot 2027-01-02 084456" src="https://github.com/user-attachments/assets/516251fb-2437-441e-ac4a-3886773632b8" />
<img width="1000" height="527" alt="Screenshot 2027-01-02 084515" src="https://github.com/user-attachments/assets/15581f62-713b-4627-a8ef-bd1d4131fd8f" />
<img width="995" height="480" alt="Screenshot 2027-01-02 084532" src="https://github.com/user-attachments/assets/e3e76931-b566-4c93-ae27-2acd74ee76fd" />
<img width="968" height="506" alt="Screenshot 2027-01-02 084547" src="https://github.com/user-attachments/assets/4836d886-1166-4268-b920-d3a4463be6d5" />
<img width="968" height="506" alt="Screenshot 2027-01-02 084547" src="https://github.com/user-attachments/assets/aa284df5-93fd-4d59-8492-b2ef4cb3e06f" />

