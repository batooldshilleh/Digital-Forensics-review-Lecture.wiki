## Step 7: Sleuth Kit

The Sleuth Kit (TSK) is a collection of command-line tools for digital forensics. It helps in analyzing disk images and file systems. This section covers how to download, install, and use Sleuth Kit on Ubuntu.

### 1. Clone the Sleuth Kit Repository

First, clone the Sleuth Kit repository from GitHub:

```bash
git clone https://github.com/sleuthkit/sleuthkit.git
```

This command will download the source code to your local machine.

### 2. Download and Install Sleuth Kit on Ubuntu

1. **Navigate to the Sleuth Kit Directory:**

   Change to the directory where the source code was cloned:

   ```bash
   cd sleuthkit
   ```

2. **Install Dependencies:**

   Ensure that all necessary dependencies are installed:

   ```bash
   sudo apt update
   sudo apt install build-essential autoconf libtool
   ```

3. **Build and Install Sleuth Kit:**

   Run the following commands to build and install Sleuth Kit:

   ```bash
   ./bootstrap
   ./configure
   make
   sudo make install
   ```

   These commands configure, build, and install Sleuth Kit on your system.

### 3. Apply Sleuth Kit Commands on Images

Once installed, you can use Sleuth Kit commands to analyze disk images. Here are some commonly used commands:

- **`mmls`**: List partitions and their details.

  ```bash
  mmls image_file
  ```

- **`mmstat`**: Show file system metadata and information.

  ```bash
  mmstat image_file
  ```

- **`fsstat`**: Display information about a file system.

  ```bash
  fsstat image_file
  ```

- **`blkstat`**: Data Unit Layer Tools, showing block statistics.

  ```bash
  blkstat image_file
  ```

- **`istat`**: Metadata Layer Tools, displaying metadata information.

  ```bash
  istat image_file [inode]
  ```

- **`ils`**: Metadata Layer Tools, listing directory contents.

  ```bash
  ils image_file
  ```

- **`fls`**: File Name Layer Tools, listing file names and directories.

  ```bash
  fls image_file
  ```

- **`img_stat`**: Show image file statistics.

  ```bash
  img_stat image_file
  ```

### References

- [Sleuth Kit GitHub Repository](https://github.com/sleuthkit/sleuthkit)
- [Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/)
