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

#### 8. **Programming Language Versions**
- **`gcc --version`**: Check the version of GCC (GNU Compiler Collection) installed.
- **`python3 -V`**: Check the installed version of Python 3.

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


2. **Editing Files with `nano`**:
   ![nano command](path-to-your-image)

3. **Compiling Programs with `gcc`**:
   ![gcc compilation](path-to-your-image)

4. **Running Python Scripts (`python3`)**:
   ![python3 command](path-to-your-image)
***
### References

- [GNU `nano` Documentation](https://www.nano-editor.org/docs.php)
- [GCC Official Documentation](https://gcc.gnu.org/onlinedocs/)
- [Python 3 Documentation](https://docs.python.org/3/)
- [Linux Command Cheat Sheet](https://linuxcommand.org/)
