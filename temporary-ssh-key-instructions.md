# Temporary SSH Public Key Instructions

## What This Does

This guide shows how to create a temporary SSH key on your local machine, install the public key on a server, test key-based login, and remove the key later when you no longer need access.

## Replace These Values

- `USERNAME`: your login name on the server
- `HOST`: the server IP address or hostname

## Prerequisites

- You can already reach the server with a password.
- Your local machine has OpenSSH tools such as `ssh`, `ssh-keygen`, and optionally `ssh-copy-id`.
- You can edit files on the server after logging in if you use the manual method.

## Command Summary

Choose one installation path after generating the key.

### Faster path with `ssh-copy-id`

Run these on your local machine:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/temp_access_key -C "temporary key for HOST" -N ""
ssh-copy-id -i ~/.ssh/temp_access_key.pub USERNAME@HOST
ssh -i ~/.ssh/temp_access_key USERNAME@HOST
```

Use this path if `ssh-copy-id` is installed. It replaces the manual copy/paste steps entirely.

### Manual path

Run these on your local machine unless noted otherwise:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/temp_access_key -C "temporary key for HOST" -N ""
cat ~/.ssh/temp_access_key.pub
ssh USERNAME@HOST
```

Then run these on the server:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
exit
```

Back on your local machine, test the key:

```bash
ssh -i ~/.ssh/temp_access_key USERNAME@HOST
```

## Step-by-Step Instructions

### Step 1. Generate a temporary SSH key pair on your local machine

Run this on your local machine:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/temp_access_key -C "temporary key for HOST" -N ""
```

What this command does:

- Creates a new SSH key pair.
- Saves the private key to `~/.ssh/temp_access_key`.
- Saves the public key to `~/.ssh/temp_access_key.pub`.
- Adds a readable comment to the public key.
- Leaves the key without a passphrase so it is easier to use temporarily.

Command breakdown:

- `ssh-keygen`: generates a new SSH key pair
- `-t ed25519`: chooses the `ed25519` key type
- `ed25519`: a modern SSH key type that is secure, fast, and widely recommended
- Use RSA only if the remote server is very old and does not support `ed25519`
- `-f ~/.ssh/temp_access_key`: writes the private key to that file path
- `-C "temporary key for HOST"`: adds a comment to the key so you can recognize it later
- `-N ""`: sets an empty passphrase

What to expect:

- Two files are created:
  - `~/.ssh/temp_access_key`
  - `~/.ssh/temp_access_key.pub`
- If the file already exists, `ssh-keygen` will ask before overwriting it.

### Step 2. Choose how to install the public key on the server

You have two options:

- Use `ssh-copy-id` if it is available on your local machine. This is the faster path.
- Use the manual path if `ssh-copy-id` is not installed or if you want to add the key yourself.

### Option A. Faster path with `ssh-copy-id`

This option replaces the entire manual copy/paste flow below. If you use `ssh-copy-id`, skip the manual steps for `cat ~/.ssh/temp_access_key.pub`, `ssh USERNAME@HOST`, `mkdir`, `chmod`, and editing `authorized_keys`.

Run this on your local machine:

```bash
ssh-copy-id -i ~/.ssh/temp_access_key.pub USERNAME@HOST
```

What this command does:

- Connects to the server and adds your public key to the remote `authorized_keys` file automatically.

Command breakdown:

- `ssh-copy-id`: copies a public key to a remote account for SSH login
- `-i ~/.ssh/temp_access_key.pub`: tells the command which public key file to install
- `USERNAME@HOST`: tells the command which remote account to update

What to expect:

- You will usually be prompted for your password once.
- The command should create `~/.ssh` if needed and update `~/.ssh/authorized_keys` automatically.

### Option B. Manual path

Use this path only if you are not using `ssh-copy-id`.

#### Step B1. Show the public key so you can copy it

Run this on your local machine:

```bash
cat ~/.ssh/temp_access_key.pub
```

What this command does:

- Prints the public key file to your terminal so you can copy the full single-line key.

Command breakdown:

- `cat`: outputs the file contents to the terminal
- `~/.ssh/temp_access_key.pub`: the public key file created in Step 1

What to expect:

- You should see one long line starting with something like `ssh-ed25519`.
- Copy the entire line exactly as shown.

#### Step B2. Log in to the server with your password

Run this on your local machine:

```bash
ssh USERNAME@HOST
```

What this command does:

- Opens an SSH session to the remote server using your normal password-based login.

Command breakdown:

- `ssh`: starts an SSH connection
- `USERNAME@HOST`: tells SSH which user account to log in as and which server to connect to

What to expect:

- The server may ask you to confirm its host key the first time.
- You should then be prompted for your password.

#### Step B3. Create the SSH directory on the server

After logging in to the server, run:

```bash
mkdir -p ~/.ssh
```

What this command does:

- Makes sure your `~/.ssh` directory exists.

Command breakdown:

- `mkdir`: creates a directory
- `-p`: creates parent directories if needed and does not fail if the directory already exists
- `~/.ssh`: the standard SSH configuration directory in your home folder

What to expect:

- Usually there is no output if the command succeeds.

Then run:

```bash
chmod 700 ~/.ssh
```

What this command does:

- Sets secure permissions on your `~/.ssh` directory.

Command breakdown:

- `chmod`: changes file or directory permissions
- `700`: gives full access to you and no access to anyone else
- `~/.ssh`: the directory whose permissions are being updated

What to expect:

- Usually there is no output if the command succeeds.

#### Step B4. Add the public key to `authorized_keys`

Still on the server, run:

```bash
nano ~/.ssh/authorized_keys
```

What this command does:

- Opens the `authorized_keys` file in the `nano` editor so you can paste in the public key.
- If the file does not exist yet, `nano` creates it when you save.

Command breakdown:

- `nano`: opens a terminal text editor
- `~/.ssh/authorized_keys`: the file that lists public keys allowed to log in

What to expect:

- Paste the full public key line from Step B1 on its own line.
- Save and exit the editor.

Then run:

```bash
chmod 600 ~/.ssh/authorized_keys
```

What this command does:

- Locks down the `authorized_keys` file so only your account can read and write it.

Command breakdown:

- `chmod`: changes file permissions
- `600`: gives read/write access to you only
- `~/.ssh/authorized_keys`: the file containing allowed public keys

What to expect:

- Usually there is no output if the command succeeds.

#### Step B5. Exit the server

Run this on the server:

```bash
exit
```

What this command does:

- Closes the current remote shell session and returns you to your local machine.

Command breakdown:

- `exit`: leaves the current shell session

### Step 3. Test login using the temporary key

Back on your local machine, run:

```bash
ssh -i ~/.ssh/temp_access_key USERNAME@HOST
```

What this command does:

- Opens an SSH session using the temporary private key instead of prompting for a password.

Command breakdown:

- `ssh`: starts an SSH connection
- `-i ~/.ssh/temp_access_key`: tells SSH which private key file to use
- `USERNAME@HOST`: tells SSH which server and user account to connect to

What to expect:

- If everything is set up correctly, you should log in without entering the server password.

## Troubleshooting

- `Permission denied (publickey)`: check that the full public key line was pasted correctly and that `~/.ssh` is `700` and `~/.ssh/authorized_keys` is `600`.
- Password prompt still appears: make sure you tested with `ssh -i ~/.ssh/temp_access_key USERNAME@HOST` and not plain `ssh USERNAME@HOST`.
- `ssh-copy-id: command not found`: your system does not have `ssh-copy-id`; use the manual path above instead.

## Cleanup

To delete the temporary key pair from your local machine, run:

```bash
rm ~/.ssh/temp_access_key ~/.ssh/temp_access_key.pub
```

What this command does:

- Removes the temporary private key and public key files from your local machine.

Command breakdown:

- `rm`: deletes files
- `~/.ssh/temp_access_key`: the temporary private key file
- `~/.ssh/temp_access_key.pub`: the matching temporary public key file

To remove the same access from the server:

1. Log in to the server.
2. Edit `~/.ssh/authorized_keys`.
3. Delete the line that matches the temporary public key.
4. Save the file.
