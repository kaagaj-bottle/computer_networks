## Introduction:

- It is a protocol that allows two machine to communicate securely over a network.
- There are two machine, a client and a server.
- Client is our host machine and server is the remote machine.
- It is a secure way to communicate between two machines.

## Setting up SSH Server

- To setup ssh server we need three things
  - A client machine
  - A host machine
  - An Authentication System

The steps for the starting an ssh server as well as client in a single machine are listed below. Here, I am using Ubuntu 22.04:

- Install ssh-server and ssh-client if not already installed
- Configuring SSH-Server to accept ssh connections:

  - check if the ssh daemon is running or not using the command: <br>
    `sudo systemctl status sshd`
    <br>
    **sshd** is daemon that runs continously in the background waiting for ssh connections

    - if the daemon is not running then install the ssh-server using the command:
      <br>
      `sudo apt install ssh-server`
    - then start ssh-serer using the command:
      <br>
      `sudo systemctl start sshd`
    - to start the daemon in startup
      <br>
      `sudo systemctl enable sshd`
    - get your ip address

- now the server and the client are set up in the machine ( as client is installed by default)
- connect to the server using the command
  <br>
  `ssh <your username>@<your ip address>`
  for me it is
  <br>
  `ssh kaagaj-bottle@192.168.1.85`
- now enter the password when asked and you are now logged in to the server

## Authentication using keys

- The authentication using password is not really secure. So, configuring authentication using public and private keys is a much better option
- In this process, the computer i.e. client generates a public key and a private key. These two keys are cryptographically matched to each other. The public key is uploaded to the server and the private key is kept hidden somewhere in the client.
- When trying to sign in to the server, the private key confirms you are who you say you are.
- For configuring key based authentication, we need to first generate public and private keys. This can be done using the following command.<br>
  `ssh-keygen -t ed25519 -f ~/.ssh/kaagaj-bottle -C "public and private keys for kaagaj-bottle and kaagaj-bottle" `
  <br>
  **Explanation**: - ssh-keygen is the generator command - -t specifies the type of algorithm. In this case it is ed25519 - -f denotes where we want to save our file - -C denotes the comments
- Now we need to send the public to the server. This can be done using the following command
  <br>
  `ssh-copy-id -i .ssh/kaagaj-bottle.pub kaagaj-bottle@192.168.1.85`
  <br>
  **Explanation**:

  - ssh-copy-id is the command name
  - -i .ssh/kaagaj-bottle.pub `kaagaj-bottle@192.168.1.85` says the we want to use the given identity file to access the given server

- Now we can turn off the password authentication from following steps
  - in your server open the sshd config file located in `/etc/ssh/sshd_config`
  - then look for PasswordAuthentication and uncomment if commented and set it to no
  - then set PermitRootLogin to no
  - then set PubkeyAthentication to yes
  - save the file and you're done
- now reload the ssh using command:
  <br>
  `sudo systemctl reload sshd`

**_The ssh authentication can be further streamlined using config file located in .ssh/config_**
