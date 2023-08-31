# How to Create a Repository Mirror

## Introduction
While our former webserver allowed direct navigation and file downloads, our shift to an object storage system meant the loss of folder listing capability. For those looking to set up mirrors of our packages, this guide is for you. Though we advocate for using our repositories over direct file downloads, understanding the path format for various Node.js versions will be crucial for those who choose the latter. For more on this, jump to [Understanding the NodeSource Distribution Server Path Format](#understanding-the-nodesource-distribution-server-path-format).

## Setting Up an RPM Mirror

### For Node.js Version >=16x

1. **Install Dependencies and Setup Repo**:
   - Replace `NODE_MAJOR` with your desired Node.js version.
     ```bash
     NODE_MAJOR=18
     yum install yum-utils createrepo curl -y
     yum install https://rpm.nodesource.com/pub_${NODE_MAJOR}.x/nodistro/repo/nodesource-release-nodistro-1.noarch.rpm -y
     rpm --import /etc/pki/rpm-gpg/NODESOURCE-NSOLID-GPG-SIGNING-KEY-EL
     ```

2. **Download Artifacts**:
   ```bash
   reposync -g --repoid=nodesource-nodejs -p /var/rpm/
   ```

3. **Prepare the Repository**:
   Navigate to the directory and initialize the repository.
   ```bash
   cd /var/rpm/nodesource-nodejs
   createrepo_c --database .
   ```

4. **Publish**: Host the files on your HTTP server.

### For Node.js Version 14x

1. **Install Dependencies and Key**:
   ```bash
   yum install yum-utils createrepo curl -y
   curl -LSs -o '/etc/pki/rpm-gpg/NODESOURCE-NODEJS-GPG-SIGNING-KEY-EL' https://rpm.nodesource.com/gpgkey/NODESOURCE-NODEJS-GPG-SIGNING-KEY-EL
   rpm --import /etc/pki/rpm-gpg/NODESOURCE-NODEJS-GPG-SIGNING-KEY-EL
   ```

2. **Manual Repo Configuration**:
   ```bash
   cat << 'EOF' > /etc/yum.repos.d/nodesource-nodejs.repo
   [nodesource-nodejs]
   name=Node.js Packages for Linux RPM based distros - $basearch
   baseurl=https://rpm.nodesource.com/pub_14.x/fc/36/$basearch
   enabled=1
   gpgcheck=1
   gpgkey=file:///etc/pki/rpm-gpg/NODESOURCE-NODEJS-GPG-SIGNING-KEY-EL
   EOF
   ```

3. **Download Artifacts**:
   ```bash
   reposync -g --repoid=nodesource-nodejs -p /var/rpm/
   ```

4. **Prepare the Repository**:
   Navigate to the directory and initialize the repository.
   ```bash
   cd /var/rpm/nodesource-nodejs
   createrepo_c --database .
   ```

5. **Publish**: Host the files on your HTTP server.

## Setting Up a DEB Mirror

### **1. Install aptly**

To begin, ensure that `aptly` is installed on your machine:

```bash
# Import the necessary key for aptly
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys A0546A43624A8331

# Update your system's package list
apt-get update

# Install aptly
apt-get install aptly
```

> 📖 **Reference**: For detailed installation instructions, visit the [official aptly download page](https://www.aptly.info/download/).

### **2. Creating the Mirror**

Set up the necessary keys and create a mirror from NodeSource:

```bash
# Fetch and store the NodeSource GPG key
curl -fsSL https://apt.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg

# Import the key to trusted keys
gpg --no-default-keyring --keyring /etc/apt/keyrings/nodesource.gpg --export | gpg --no-default-keyring --keyring trustedkeys.gpg --import

# Create a mirror named "nodesource-distributions"
aptly -keyring=/etc/apt/keyrings/nodesource.gpg mirror create nodesource-distributions https://apt.nodesource.com/node_20.x nodistro main
```

### **3. Updating the Mirror**

Keep the mirror synchronized with the original repository:

```bash
# Update the "nodesource-distributions" mirror
aptly mirror update nodesource-distributions
```

### **4. Publishing the Mirror**

Before making your mirrored packages available, you'll need to create a snapshot and publish it:

1. **Snapshot Creation**

    ```bash
    # Create a snapshot from the "nodesource-distributions" mirror
    aptly snapshot create monday-updates from mirror nodesource-distributions
    ```

    > 🔐 **Note**: Ensure you have a GPG key configured. If not, you can import an existing one or follow this [guide](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key?platform=linux) to create a new one.

2. **Publish the Snapshot**

    ```bash
    # Publish the snapshot, setting up the directory structure
    aptly publish snapshot monday-updates
    ```

3. **Serve the Repository**

    ```bash
    # Start the aptly server to make the repository accessible
    aptly serve
    ```

---

> 📚 **Further Reading**: For more details and advanced configurations, consult the [official aptly documentation](https://www.aptly.info/doc/overview/).

## Deciphering the NodeSource Distribution Server Path Format

### Node.js Version 16 and Later:

**Example URL**: [Node.js v16 RPM Package](https://rpm.nodesource.com/pub_16.x/nodistro/nodejs/x86_64/nodejs-16.20.2-1nodesource.x86_64.rpm)

**Path Components**:
- **rpm.nodesource.com**: Our Node.js RPM package domain.
- **pub_16.x**: Represents the Node.js 16 major version, inclusive of all minor and patch versions.
- **nodistro**: A generic package adaptable for any RPM-based distribution.
- **nodejs**: Package or category name.
- **x86_64**: Denotes the architecture, often `x86_64` for 64-bit systems.
- **nodejs-16.20.2-1nodesource.x86_64.rpm**: Here, `16.20.2` pinpoints the Node.js version.

### Node.js Version 14:

**Example URL**: [Node.js v14 RPM Package](https://rpm.nodesource.com/pub_14.x/fc/36/x86_64/nodejs-14.21.3-1nodesource.x86_64.rpm)

**Path Components**:
- **rpm.nodesource.com**: Our Node.js RPM package domain.
- **pub_14.x**: Signifies the Node.js 14 major version.
- **fc/36**: Represents Fedora 36 distribution version, though its omission still ensures compatibility with most RPM-based distributions.
- **x86_64**: Denotes the architecture.
- **nodejs-14.21.3-1nodesource.x86_64.rpm**: Here, **14.21.3** identifies the Node.js version.

> **Note**: Presence of 'fc/36' doesn't limit the package to Fedora 36; it's compatible with almost all RPM-based distributions.





