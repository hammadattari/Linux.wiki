## Login system remote user without password via SSH with the help of RSA key pair used for password-less authentication
SSH has two components SSH Client and SSH Server. 
if we want to connect my system 

![SSH](https://github.com/hammadattari/Linux/assets/44769452/f8af7608-f51c-4574-81ac-25653b0fc1ec)

### Step-1: Check Hammad System Where SSH Client is installed or not.
      * The `ssh`  issue on the terminal shows output like the following so there is no need to install the SSH client.
      *  for example, if SSH Client is not installed on Ubuntu issue `apt installed ssh client`.
     

![ssh client](https://github.com/hammadattari/Linux/assets/44769452/f7511b90-6f4d-4f81-800d-ea093cf90753)

### Step-2: Go to Sajjad System and Check the Server installed on the system.
    *  ` ssh sajjad@sajjadsystem` if not then install with `apt install ssh`
    *  I am also checking my local system to have an SSH server to issue a command on my system `ssh localhost` connect like the following image
    *  if there is no issue  `apt install ssh` to install the ssh server
![ssh Server](https://github.com/hammadattari/Linux/assets/44769452/5599cafc-dfa3-4e93-a5a6-70df93b72295)
