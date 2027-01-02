# Bandit Level 3 → Level 4 – Document Explanation

## 1. Level Goal

The password for the next level (bandit4) is stored in a hidden file inside the `inhere` directory. In this challenge, you will learn how to locate and read hidden files in Linux. Hidden files in Linux usually begin with a dot (`.`), and the normal `ls` command does not display them. You need to use `ls -a` to view hidden files.

## 2. Connect to the Server

Open your Kali Linux terminal and connect to the Bandit server using SSH:

    ssh bandit3@bandit.labs.overthewire.org -p 2220

## 3. List the Files

Use the `ls` command to display the files and directories in your home directory:

    ls

You will see a directory named:

    inhere

## 4. Enter the Directory

Use the `cd` command to enter the `inhere` directory:

    cd inhere

## 5. Find the Hidden File

Use the `ls -a` command to display all files, including hidden files:

    ls -a

You will see a hidden file. Its name begins with a dot (`.`).

## 6. Read the Hidden File

Use the `cat` command followed by the hidden filename to display its contents.

For example, if the hidden file is named `.hidden`, enter:

    cat .hidden

The terminal will display the password for the next level (bandit4).

## 7. Understand the Commands

- `ls` – Displays files and directories.
- `ls -a` – Displays all files, including hidden files.
- `cd` – Changes the current directory.
- `cat` – Displays the contents of a file.
- `file` – Identifies the type of a file.
- `du` – Shows disk space usage.
- `find` – Searches for files and directories.

## 8. Result

After executing the correct `cat` command, the terminal displays the password stored inside the hidden file. Copy this password because you will need it to log in to the next level, bandit4.

## 9. What You Learned

In this level, you learned how to locate and read hidden files in Linux. You also learned that hidden files begin with a dot (`.`) and that the `ls -a` command displays hidden files along with normal files and directories.
<img width="858" height="505" alt="Screenshot 2027-01-02 092800" src="https://github.com/user-attachments/assets/d0a657d0-fa02-4ad1-b381-0b1f837aed28" />
<img width="844" height="503" alt="Screenshot 2027-01-02 085617" src="https://github.com/user-attachments/assets/c2694aff-6ba5-4cb2-a775-f01c1a398096" />
<img width="1043" height="486" alt="Screenshot 2027-01-02 085559" src="https://github.com/user-attachments/assets/bf06ba4e-b1d8-4751-8e54-3ebfcfbbf5e6" />
<img width="994" height="501" alt="Screenshot 2027-01-02 092914" src="https://github.com/user-attachments/assets/2b231a89-a442-46c3-99a8-c413ffe94f83" />
