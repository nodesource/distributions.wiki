With our newly updated repository, users now have the flexibility to select a specific version of Node.js to install, empowering them to cater their development environments to their precise needs.

**Pre-requisite**: Ensure your system's repository settings have been appropriately configured to use the new repository.

---

### Instructions for Debian Systems:

1. **List Available Node.js Versions**:

    Before installing Node.js, you might want to see which versions are available in the repository. 

    ```bash
    # Display available versions of Node.js from the repository
    apt-cache policy nodejs
    ```

2. **Choose and Install a Specific Node.js Version**:

    Once you've decided on a version, you can install it using the following command, replacing `<version>` with your chosen version:

    ```bash
    # Install a specific version of Node.js. Replace '<version>' with the desired version number
    apt-get install nodejs=<version>
    ```

    **Example**:

    If you wish to install version `18.16.0-1nodesource1` of Node.js:

    ```bash
    # Install Node.js version 18.16.0-1nodesource1
    apt-get install nodejs=18.16.0-1nodesource1
    ```

---

### Instructions for RPM Systems:
    > You must have the repo installed -> `sudo yum install https://rpm.nodesource.com/pub_20.x/nodistro/repo/nodesource-release-nodistro-1.noarch.rpm -y`, change the version `pub_20` as needed.
 
1. **List Available Node.js Versions**:

    Before installing Node.js, you might want to see which versions are available in the repository. 

    **yum Example**:
    ```bash
    yum --showduplicates --repoid=nodesource-nodejs list nodejs
    ```

    **dnf Example**:
    ```bash
    dnf repository-packages nodesource-nodejs list --showduplicates
    ```

2. **Choose and Install a Specific Node.js Version**:
    Once you've decided on a version, you can install it using the following command, replacing `<version>` with your chosen version:

    ```
    yum install nodejs-<version>-1nodesource --setopt=nodesource-nodejs.module_hotfixes=1 -y
    ```

    **Example**:

    ```bash
    yum install nodejs-20.7.0-1nodesource --setopt=nodesource-nodejs.module_hotfixes=1 -y
    ```

---

Thank you for choosing our repository for your Node.js needs. Should you require further guidance, do not hesitate to reach out.