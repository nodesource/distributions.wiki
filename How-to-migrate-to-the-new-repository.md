### Important information
We would like to inform you that **we will no longer release new versions in the old repository**. From now on, all future updates and releases will be made using the new repository. In order to facilitate this transition, certain configurations will need to be adjusted accordingly. We believe this change will streamline our development process and ensure a more efficient distribution of updates. We appreciate your understanding and cooperation during this transition.


## Debian Configuration Guide

1. Delete the configuration files from the previous repository
```bash
rm /etc/apt/keyrings/nodesource.gpg
rm /etc/apt/sources.list.d/nodesource.list
```

2. Setup the new repository
```bash
NODE_MAJOR=18
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODE_MAJOR}.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
```

**NOTE:** For Ubuntu, /etc/apt/keyrings/ needs to exist. Or just store it in the default Ubuntu keyring folder /usr/share/keyrings:
```bash
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/nodesource.gpg
```

3. Now, to install Node.js, all you need to do is run
```bash
sudo apt-get update
sudo apt-get install -y nodejs
```

## RPM Configuration Guide

1. Delete the configuration files from the previous repository.
```bash
rm /etc/yum.repos.d/nodesource*.repo
```

2. Setup the new repository, follow these instructions
```bash
NODE_MAJOR=18
sudo yum install https://rpm.nodesource.com/pub_${NODE_MAJOR}.x/nodistro/repo/nodesource-release-nodistro-1.noarch.rpm -y
```

3. Now, to install Node.js, all you need to do is run
```bash
sudo yum install nodejs -y
```