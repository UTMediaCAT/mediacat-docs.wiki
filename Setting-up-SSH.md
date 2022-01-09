# Windows 
* Install Mobaxterm [Here](https://mobaxterm.mobatek.net/download-home-edition.html)
* Click `tools` then `MobaKeyGen`
* Click `generate`
* Move your mouse over the blank space to generate randomness (dont ask me why)
* Then enter a passphase and enter it again to confirm (make sure you dont forget it)
* Finally click save `private key` and afterwards save `public key`. (Make sure you keep your private and public key is a safe place)

# Linux and mac
* use command `ssh-keygen` and follow instructions
* https://docs.oracle.com/cd/E19683-01/806-4078/6jd6cjru7/index.html
* run `ls ~/.ssh/` you should see `id_rsa.pub` key there

# Adding public key to server
* Provide your public key (id_rsa.pub) to the person who has ssh access to the server ( we'll call this person admin)
* Ask admin to run the following commands

  `scp [path to id_rsa.pub] user@remote.example.com:/tmp/id_rsa.pub`

  scp transfers the id_rsa.pub on admin's local machine to the desired server

  `ssh user@remote.example.com`

  `cat /tmp/id_rsa.pub >> ~/.ssh/authorized_keys`

  `>>` appends the contents of `/tmp/id_rsa.pub` to `~/.ssh/authorized_keys`. 

  If you overwrite this file no one will have access to the server, so be careful.
## [Google doc with ips and passwords](https://docs.google.com/document/d/1fyLm5AKwlvRbGuHQWboLY0HdkufLWsqT8C11e4Q2yR0)
# Additional notes
* Additional notes can be found in this [google doc](https://docs.google.com/document/d/1X47ZSj8U6fVSQYuwgMe3kL9czuSuxA4n69txKXT0URQ/edit)
  
  

