# Bandit Level 2 – Document Explanation

## 1. Level Goal

The password for the next level (bandit2) is stored in a file called `-` in the home directory of bandit1.

In this challenge, you need to learn how to read a file whose name is a special character (`-`).

## 2. Connect to the Server

Open your Kali Linux terminal and enter:

    ssh bandit1@bandit.labs.overthewire.org -p 2220

Enter the password obtained from the previous level.

**Explanation:**

- `ssh` – Secure Shell, used to connect to a remote computer.
- `bandit1` – Username.
- `bandit.labs.overthewire.org` – Server address.
- `-p 2220` – Specifies the server port.

## 3. List Files Using ls

After logging in, execute:

    ls

**Explanation:**

The `ls` command displays the files and directories in the current directory.

**Expected output:**

    -

This means there is a file named `-`.

## 4. Read the File Using cat

Normally, we use `cat` to read a file:

    cat filename

But the filename in this challenge is only `-`.

If you run:

    cat -

Linux may interpret `-` as standard input rather than the filename.

Therefore, use:

    cat ./-

**Explanation:**

- `cat` – Displays file contents.
- `.` – Represents the current directory.
- `/` – Separates the directory from the filename.
- `-` – The actual filename.

The command tells Linux to read the file named `-` from the current directory.

## 5. Retrieve the Password

Execute:

    cat ./-

The terminal will display the password for Bandit Level 2.

Keep this password private because you will need it to access the next level.

## 6. Connect to Bandit Level 2

First, exit the current SSH session:

    exit

Then connect to the next level:

    ssh bandit2@bandit.labs.overthewire.org -p 2220

Enter the password displayed in the previous step.

## 7. Commands Used

| Command | Purpose |
|---|---|
| `ssh` | Connects to a remote server. |
| `ls` | Lists files and directories. |
| `cat` | Displays file contents. |
| `exit` | Closes the SSH connection. |

## 8. Important Linux Concept

### Special Filenames in Linux

Linux allows filenames containing special characters, including hyphens.

A filename beginning with `-` can sometimes be interpreted as a command-line option.

Using `./` before the filename helps avoid this problem.

**Example:**

    cat ./-

## 9. Learning Outcomes

After completing this challenge, you should understand:

1. How to connect to a remote Linux server using SSH.
2. How to list files using `ls`.
3. How to read files using `cat`.
4. Why filenames beginning with `-` can cause confusion.
5. How to use `./` to specify a filename in the current directory.

## 10. Conclusion

In this challenge, I learned how to identify and read a file with a special filename in Linux.

The main command used to solve this challenge was:

    cat ./-

This challenge helped me understand how Linux handles special filenames and how to access them correctly using terminal commands.
<img width="801" height="494" alt="Screenshot 2027-01-02 085547" src="https://github.com/user-attachments/assets/bc9eb4bb-b2fa-4c8c-9766-e1336ec616cd" />
<img width="1043" height="486" alt="Screenshot 2027-01-02 085559" src="https://github.com/user-attachments/assets/99a3581f-e2cb-4f68-94a3-61e3a0d56619" />
<img width="844" height="503" alt="Screenshot 2027-01-02 085617" src="https://github.com/user-attachments/assets/261cc068-d76e-4df6-9ea0-e7b6003293b0" />
