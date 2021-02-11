Admin user

`set system login user <username> full-name "<full_name>"`

`set system login user <username> authentication plaintext-password <password>`

RSA public key auth

`ssh-keygen -t rsa `

`scp id_rsa.pub william@10.0.17.134:/home/william/.ssh/`

`loadkey william /home/william/.ssh/id_rsa.pub`



