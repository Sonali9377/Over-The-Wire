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
