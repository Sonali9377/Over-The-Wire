# Level 1 

# Bandit Level 1 – Finding the Password and Logging In

## Level Goal

The password for the next level is stored in a file called `readme`, located in the home directory.

Use this password to log in to `bandit1` using SSH on port `2220`.

## Step 1: Find the Password

After logging in as `bandit0`, I used the following command in the Kali Linux terminal to read the contents of the `readme` file:

```bash
cat readme
```

The command displayed the password for the next level (`bandit1`).

## Step 2: Log in to Bandit Level 1

I entered the following SSH command in the Kali Linux terminal:

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

After running the command, I was prompted to enter the password.

I entered the password obtained in Step 1:

```text
6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```

After entering the correct password, I successfully logged in to the `bandit1` account.

## Commands Used

| Command | Purpose |
|---|---|
| `cat readme` | Reads the password stored in the readme file. |
| `ssh bandit1@bandit.labs.overthewire.org -p 2220` | Connects to the Bandit Level 1 server using SSH. |

## Conclusion
<img width="624" height="395" alt="image" src="https://github.com/user-attachments/assets/097a1568-e38d-437b-8ead-5a94f4f3f469" />
<img width="624" height="400" alt="image" src="https://github.com/user-attachments/assets/b09d8e1e-d262-4506-a4a6-1ad421127a80" />
<img width="624" height="380" alt="image" src="https://github.com/user-attachments/assets/6d711243-9988-47ae-9bae-50572dd1cca9" />




I successfully retrieved the password from the `readme` file and used it to log in to Bandit Level 1.

