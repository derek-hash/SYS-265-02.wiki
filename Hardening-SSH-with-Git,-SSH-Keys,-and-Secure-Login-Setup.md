In this lab, I focused on securing SSH access to a remote server (docker01) by configuring passwordless login using SSH key pairs. This was part of a broader goal to enhance the security of the system by eliminating the need for password-based login, which is vulnerable to brute-force attacks. I also used Git for version control to track changes made to my SSH hardening script (secure-ssh.sh). This journal documents the process of creating an SSH key pair, configuring SSH login, using Git for version control, and troubleshooting common issues encountered during the setup.

#Git Usage

Cloning the Repository

To begin, I cloned my GitHub repository to the local machine where I was performing the SSH hardening. The repository was organized to include scripts for different security tasks, and I needed to add my SSH hardening script to it.

    git clone https://github.com/username/SYS-265-02.git
    cd SYS-265-02

### Making Changes

I created a script called secure-ssh.sh which automates the process of configuring passwordless SSH for a user. The script takes a username as an argument, creates the user, sets up the .ssh directory, and copies the public key to the authorized_keys file.

I also removed any direct password-based login configurations and ensured that only SSH key authentication was enabled.

### Committing and Pushing Changes

After creating and testing the script locally, I added it to the Git repository:

    git add secure-ssh.sh
    git commit -m "Add secure-ssh.sh script for setting up passwordless SSH login"
    git push

This pushed my updates to the GitHub repository, where the script can be accessed for future use or revision.

# Handling Merge Conflicts

While pushing the changes, I encountered a merge conflict because there were new changes in the remote repository that I had not yet pulled to my local machine. I resolved this by first pulling the latest changes:

    git pull

I reviewed the conflict, merged the changes, and then pushed the resolved version.

SSH Key Setup

### Creating the RSA Keypair

I created an RSA key pair on my local machine using the ssh-keygen command. The key pair is used for authenticating SSH connections without a password. I ran the following command:

    ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa

I did not set a passphrase, as the goal was to create a key that could be used for automation and passwordless login.

### Copying the Public Key to the Remote Server

Once the RSA key pair was generated, I needed to copy the public key to the remote server (docker01) so that the server would accept SSH connections from my local machine. I used scp to copy the public key to the server:

    scp ~/.ssh/id_rsa.pub root@docker01:/root/web01_rsa.pub

# Configuring the Remote Server for SSH Key Authentication

I logged into docker01 and manually set up the user champuser to use SSH key authentication for login. First, I created the user:

    sudo useradd -m -s /bin/bash champuser

Then, I created the .ssh directory and copied the public key into the authorized_keys file:

    sudo mkdir -p /home/champuser/.ssh
    sudo cp /root/web01_rsa.pub /home/champuser/.ssh/authorized_keys

I then set the correct permissions for the .ssh directory and the authorized_keys file:

    sudo chmod 700 /home/champuser/.ssh
    sudo chmod 600 /home/champuser/.ssh/authorized_keys
    sudo chown -R champuser:champuser /home/champuser/.ssh

Finally, I tested the SSH login from my local machine to docker01 using the following command:

    ssh champuser@docker01

The passwordless login was successful, and I could securely access the remote server without being prompted for a password.

# Troubleshooting

### Issue 1: Public Key Not Found

Initially, I faced issues with the key not being copied correctly. I resolved this by ensuring that the correct path to the public key file was used in both the scp and cp commands. The public key had to be copied from /root/web01_rsa.pub to the target user’s .ssh/authorized_keys file.

### Issue 2: Incorrect Permissions on .ssh Directory

SSH requires strict permissions on the .ssh directory and the authorized_keys file. If the permissions are too permissive, SSH will refuse to use the key for authentication. I fixed this by setting the correct permissions using chmod and ensuring that the user owned the .ssh directory and its contents.

### Issue 3: Firewall Blocking SSH Access

In some cases, firewall settings may block SSH access. I checked and adjusted the firewall settings to ensure that port 22 was open for SSH:

    sudo ufw allow ssh

This ensured that the firewall allowed incoming SSH connections to the server.