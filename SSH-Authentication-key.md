In your terminal use the following command:

`ssh-keygen`

and follow the instructions.

Than use the next command to copy the public key to the remote host machine

`ssh-copy-id pi@192.168.1.179`

Enter the password of the account you used.

Now you can ssh into the remote machine without the need of your password.
