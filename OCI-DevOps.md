# create ssh directory
```
mkdir .ssh
```
# Create public(pem) and private key pair

```
ssh-keygen -t rsa -f $HOME/.ssh/id-rsa -C 'upskillcloud@gmail.com'
```

```
ssh-keygen -f ~/.ssh/id-rsa.pub -e -m pkc8
```

# Create api key from the pem format of public key

