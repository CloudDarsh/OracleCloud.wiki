# create ssh directory
```
mkdir .ssh
```
# Create public(pem) and private key pair

```
ssh-keygen -t rsa -f $HOME/.ssh/id-rsa -C 'upskillcloud@gmail.com'
```

```
ssh-keygen -f ~/.ssh/id-rsa.pub -e -m pkcs8
```

# Create api key from the pem format of public key


# create a config file in .ssh folder and update below configuration
```
Host devops.scmservice.*.oci.oraclecloud.com
User upskillincloud@gmail.com@upskilloci
IdentityFile <PathToYourSSHPrivateKey>
```

# validate git config

```
git config user.email "abc@def.com"
git config user.name "bac def"
```

