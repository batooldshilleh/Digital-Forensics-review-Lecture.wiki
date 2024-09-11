## Step 3: Applying Essential Linux Commands

This step involves applying a variety of basic and advanced Linux commands, including file management, system navigation, compiling code, and working with programming languages. These commands are essential for interacting with the Linux system and performing tasks efficiently.

### Command Breakdown

#### 1. **File and Directory Management**
- **`cd directory_name`**: Change to the specified directory.
- **`cd ..`**: Move one step backward (to the parent directory).
- **`cd /`**: Navigate to the root directory.
- **`cd ~`**: Go to the user's home directory (`/home/username`).

- **`ls`**: List the contents of the current directory.
- **`ls -l`**: List the contents with detailed permissions and attributes.

- **`pwd`**: Print the current working directory.

- **`mkdir directory_name`**: Create a new directory.
- **`cp file1 file2`**: Copy file1 to file2.
- **`cp -r directory1 directory2`**: Copy directory1 to directory2, including all its subdirectories and files.
- **`mv file1 file2`**: Move or rename a file or directory.

- **`rm file`**: Delete a file.
- **`rm -r directory`**: Delete a directory and all its contents.

#### 2. **Text Editing with `nano`**
- **`nano file`**: Open `nano` text editor to create or edit the file.
    - Use `Ctrl + O` to save changes and `Ctrl + X` to exit.
    - Useful for editing configuration files and writing code.

#### 3. **Displaying and Manipulating Files**
- **`cat file`**: Display the contents of a file.

- **`echo "text" > file`**: Write text to a file (overwrites the content).
- **`echo "text" >> file`**: Append text to the end of a file without overwriting the existing content.

- **`| (pipe)`**: Used to chain commands together. For example: `ls -l | grep <pattern>` filters the `ls` output for a specific pattern.

- **`man command`** or **`info command`**: Get detailed usage information for a command.

#### 4. **Compression and Extraction**
- **`tar xzf {filename}`**: Extract a compressed tarball with `tgz` or `tar.gz` extension.
- **`tar xjf {filename}`**: Extract a compressed tarball with `bz`, `tbz2`, or `tar.bz` extensions.

#### 5. **System Information**
- **`uname -a`**: Display detailed information about the current kernel version.
- **`lsblk`**: List all block devices in a tree format, showing disks and partitions.
- **`fdisk -l sudo`**: Show detailed partition information.
- **`df -h`**: Display available disk space in a human-readable format.

#### 6. **Compiling and Running Programs**
- **`gcc file.c -o output`**: Compile a C program using `gcc` (GNU Compiler Collection).
    - Example: `gcc hello.c -o hello` compiles `hello.c` and creates an executable called `hello`.
    - Run the compiled program using `./hello`.

- **`python3 script.py`**: Run a Python script using Python 3.
    - Example: `python3 myscript.py` runs the `myscript.py` Python program.

#### 7. **Creating and Editing Files**
- **`touch file`**: Create a new empty file.
- **`echo "I am file1" > file1`**: Write text into `file1`.
- **`cat file1`**: Display the contents of `file1`.

***

### Screenshots

*Below are some screenshots demonstrating the use of key commands.*

1. **Navigating Directories (`cd`)**:
   ```bash
    cd Director
   ```
   ![cd command](https://github.com/user-attachments/assets/1d81e7ab-4c10-42f3-aeff-7f4fc76084e0)

   ```bash
    cd ..
   ```
   ![cd.. command](https://github.com/user-attachments/assets/674b88a4-a03e-43ca-ab7f-77b2867b852e)

   ```bash
    cd /
   ```
   ![cd / command](https://github.com/user-attachments/assets/a2c7f84d-721b-4626-9156-d48654194272)


   ```bash
    cd ~
    # or 
    cd
   ```
   ![cd ~ command](https://github.com/user-attachments/assets/b832f138-10e0-4c93-94d0-81abc4ab39c9)

   ```bash
    ls
   ```
   ![ls](https://github.com/user-attachments/assets/e9a8839f-4291-49d3-8c6b-02b065c7dcd9)

   ```bash
    ls -l
   ```
   ![ls -l](https://github.com/user-attachments/assets/0c5cd503-05a2-4f65-ab22-aca092594b0e)

   ```bash
    pwd
   ```
   ![pwd](https://github.com/user-attachments/assets/413c0548-5e69-4ce7-90a3-eea2d7ca6094)

   ```bash
    mkdir directory_name
   ```
   ![mkdir](https://github.com/user-attachments/assets/81bc4341-0580-4da4-b12a-3f0fff8001e4)

   ```bash
    cp -r directory1 directory2
   ```
   ![cp -r](https://github.com/user-attachments/assets/49c993a4-8cbb-48a9-ad9e-3eba3fe4290c)

   ```bash
    cp file1 file2
   ```
   ![cp](https://github.com/user-attachments/assets/6211742c-ed88-4d75-84ea-44d63bfbea98)

   ```bash
    mv file1 file2
   ```
   ![mv for rename](https://github.com/user-attachments/assets/6cc43dbf-2d3e-42ba-9e2b-1527cabf3f6c)

   ```bash
    rm file
   ```
   ![rm](https://github.com/user-attachments/assets/09782812-172d-482f-a983-01659e0290f1)

   ```bash
    rm -r directory
   ```
   ![rm -r](https://github.com/user-attachments/assets/4cf3b513-7af4-4c0c-8547-c13da505f095)

2. **Editing Files with `nano`**:

   ```bash
    nano file_name
   ```
   ![nano command](https://github.com/user-attachments/assets/97e111b0-4841-41d1-a718-bc2dfceb4640)
   ![nano](https://github.com/user-attachments/assets/190cbd21-5da5-4849-8d92-fd74025f59bb)

3. **Displaying and Manipulating Files**:

    ```bash
     cat file
    ```
    ![cat](https://github.com/user-attachments/assets/76e55150-9268-491c-b6f5-53c07941c165)

    ```bash
     echo "text" > file
    ```

    ![echo >](https://github.com/user-attachments/assets/047544c3-baad-48c2-b0f4-74f1138c4fe8)

    ```bash
     echo "text" >> file
    ```
    ![echo >>](https://github.com/user-attachments/assets/5d91e298-31c9-4380-b88c-5a57dc2f18d4)

    ```bash
     ls -l | grep
    ```
    ![pipe](https://github.com/user-attachments/assets/d37a015a-5d4b-4192-bb56-f293869402fc)

    ```bash
     man command
    ```
    ![man](https://github.com/user-attachments/assets/74833197-4197-4e54-af6a-f2017786bc3e)
    ![man res](https://github.com/user-attachments/assets/c18072e6-d961-4058-807e-6bfef117aef9)

    ```bash
     info command
    ```
    ![info](https://github.com/user-attachments/assets/8959145f-88ea-46f6-861c-9c8fe188fb86)
    ![info res](https://github.com/user-attachments/assets/ca02a51f-3ef6-4371-9673-8a4e81fefa92)
4. **Compression and Extraction**

  **Compression tar**

    ```bash
     tar cjf file.tar file_name
    ```

 * czf are options for the command.

   * c tells tar to create a new archive.
   * z tells it to compress the archive with gzip.
   * f indicates that the next part (file.tar) is the name of the archive file to create.

    ![tar Compression](https://github.com/user-attachments/assets/210b9815-daf5-4941-8a9a-4ea176cd25c2)

 **Extraction tar**

    ```bash
     tar xjf file.tar
    ```

* xzf are options for the command:

    * x tells tar to extract the contents of the archive.
    * z tells it to decompress the archive using gzip.
    * f indicates that the next part (file.tar) is the name of the archive file to extract.

    ![tar Extraction](https://github.com/user-attachments/assets/530cbf05-21f0-48ca-baaa-5787f6fd6b19)

  **Compression bz2**
    ```bash
     tar cjf file.bz2 file_name
    ```
 * cjf are options for the command.

   * c tells tar to create a new archive.
   * j tells it to compress the archive using bzip2.
   * f indicates that the next part (file.tar) is the name of the archive file to create.

    ![tar Compression](https://github.com/user-attachments/assets/12b706bf-6e89-42ed-ac15-01b37c61e1d5)

 **Extraction bz2**

    ```bash
     tar xjf file.bz2
    ```
* xjf are options for the command:

    * x tells tar to extract the contents of the archive.
    * j tells it to compress the archive using bzip2.
    * f indicates that the next part (file.tar) is the name of the archive file to extract.
    ![tar Extraction](https://github.com/user-attachments/assets/6fd1da93-f3c4-4354-bcc1-8ef55275a7af)

5. **System Information**

    ```bash
     uname -a
    ```
    ![uname](https://github.com/user-attachments/assets/aeff9a85-4064-4f55-8365-e1a33eb8b6f4)

    ```bash
     lsblk
    ```
    ![lsblk](https://github.com/user-attachments/assets/fd333328-4c19-4a11-ba1e-608b94a289a4)

    ```bash
     sudo fdisk -l
    ```
    ![fdisk](https://github.com/user-attachments/assets/df636e4f-1127-42d6-ade5-2648bab6c1eb)

    ```bash
     df -h
    ```
    ![df](https://github.com/user-attachments/assets/e2fd87f6-1cc5-46b8-8312-ae6d32f081d7)

6. **Creating and Editing Files**:
   * create c file use nano  and touch
   ![c](https://github.com/user-attachments/assets/1ea48be1-6578-4bc2-b057-1280682ac8d0)
   * create python file use touch 
   ![py](https://github.com/user-attachments/assets/79da5c9e-c761-4d57-80d9-c26094061c58)

7. **Compiling and Running Programs**:
  * gcc:
   ```bash
   gcc file.c -o outputfilr 
   ```
   aftar that 
   ```bash
   ./outputfilr
   ```
  ![gcc](https://github.com/user-attachments/assets/30fc05e1-d583-4d79-b4d4-564c80f798be)
  * python:
   ```bash
   python file.py 
   ```
  ![python](https://github.com/user-attachments/assets/b11a00c1-b8bf-421d-88ac-09ea68bb7180)

***
### References

- [GNU `nano` Documentation](https://www.nano-editor.org/docs.php)
- [GCC Official Documentation](https://gcc.gnu.org/onlinedocs/)
- [Python 3 Documentation](https://docs.python.org/3/)
- [Linux Command Cheat Sheet](https://linuxcommand.org/)
