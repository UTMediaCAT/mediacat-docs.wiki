# Prerequisites
* Linux, Mac
  * none
* Windows 
  * install [wsl2](https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10)
    * this is basically a linux vm for windows
  * alternatively you can use putty and filezilla, but if you can use wsl2 use it

# Creating ssh key
* use command `ssh-keygen` and follow instructions
* https://docs.oracle.com/cd/E19683-01/806-4078/6jd6cjru7/index.html
* run `ls ~/.ssh/` you should see `id_rsa.pub` key there

# Adding public key to server
* Provide your id_rsa.pub the person who has ssh access to the server ( we'll call this person admin)
* Ask admin to run the following commands

  `scp [path to id_rsa.pub] user@remote.example.com:/tmp/id_rsa.pub`

  scp transfers the id_rsa.pub on admin's local machine to the desired server

  `ssh user@remote.example.com`

  `cat /tmp/id_rsa.pub >> ~/.ssh/authorized_keys`

  `>>` appends the contents of `/tmp/id_rsa.pub` to `~/.ssh/authorized_keys`. 

  If you overwrite this file no one will have access to the server, so be careful.

# Additional notes
* Additional notes can be found in this [google doc](https://docs.google.com/document/d/1X47ZSj8U6fVSQYuwgMe3kL9czuSuxA4n69txKXT0URQ/edit)
  
  

