# OverTheWire – Bandit Level 0

## Level Goal

The goal of this level is to log in to the Bandit game using SSH. The host is
`bandit.labs.overthewire.org`, on port `2220`. The username is `bandit0` and
the password is `bandit0`.

## Step 1: Open Kali Linux Terminal

Open the Kali Linux terminal.

## Step 2: Connect to the Remote Server

Run the following command:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

## Step 3: Verify the SSH Host

The first time you connect, you may see this message:

```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type `yes` and press Enter to accept the server's SSH host key. Only do this
when you are confident you are connecting to the intended server.

## Step 4: Enter the Password

When prompted, enter the password:

```text
bandit0
```

Press Enter. The password will not be displayed while you type; this is normal.

## Step 5: Verify Successful Login

After a successful login, the terminal prompt should look similar to:

```text
bandit0@bandit:~$
```

This indicates that you are logged in to the Bandit Level 0 account.

## Conclusion

In this level, I learned how to connect to a remote Linux server using SSH,
specify a non-standard port, accept an SSH host key, and authenticate with a
username and password.

**Next challenge:** [Bandit Level 0 → Level 1](https://overthewire.org/wargames/bandit/bandit1.html)

**Official website:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
<img width="624" height="562" alt="image" src="https://github.com/user-attachments/assets/b98c4d35-9c8d-4b00-a676-771e380f12a5" />
<img width="624" height="449" alt="image" src="https://github.com/user-attachments/assets/8ef72315-f723-4f0d-88a2-5b09b83bd8b0" />
<img width="624" height="474" alt="image" src="https://github.com/user-attachments/assets/33d362a7-4092-481e-84b4-b83356a1a48d" />
<img width="624" height="198" alt="image" src="https://github.com/user-attachments/assets/792cbbf7-6fd8-45f7-bdd5-0b088fcbf75e" />



