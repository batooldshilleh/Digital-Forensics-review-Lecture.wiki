## Step 9: Linux Systems and Artifacts

This step explores some basic Linux commands and file system artifacts to understand file creation, manipulation, and inode reference.

### 1. Create and Inspect Files

1. **Create a File with `touch`:**

   Run the following command to create an empty file named `file1`:

   ```bash
   touch file1
   ```

2. **Write Content to the File with `echo`:**

   Use the `echo` command to add content to `file1`:

   ```bash
   echo "i am file1" > file1
   ```

3. **View the File Content with `cat`:**

   Display the contents of `file1`:

   ```bash
   cat file1
   ```

4. **Inspect File Metadata with `stat`:**

   Show detailed information about `file1`:

   ```bash
   stat file1
   ```

   Look for information such as inode number and link count.

### 2. Create Hard Links

1. **Create a Hard Link with `ln`:**

   Create a hard link `file2` pointing to `file1`:

   ```bash
   ln file1 file2
   ```

2. **Inspect the Hard Link with `stat`:**

   Check the metadata of `file2`:

   ```bash
   stat file2
   ```

   - You should see that `file2` has the same inode number as `file1`, and the link count of `file1` should have increased by 1.

3. **View Content of the Hard Link with `cat`:**

   Display the content of `file2`:

   ```bash
   cat file2
   ```

4. **Verify Link Count with `stat`:**

   Check the link count of `file1` again to confirm that it has increased:

   ```bash
   stat file1
   ```

   - The link count should now be 2, indicating that both `file1` and `file2` reference the same inode.

### Explanation

- **Inodes**: Both `file1` and `file2` point to the same inode, meaning they are different names for the same file data on disk.
- **Link Count**: The link count reflects the number of filenames pointing to the same inode. Initially, `file1` has a link count of 1. After creating `file2`, the link count of `file1` increases to 2.

### References

- [Linux `touch` Command](https://man7.org/linux/man-pages/man1/touch.1.html)
- [Linux `echo` Command](https://man7.org/linux/man-pages/man1/echo.1.html)
- [Linux `cat` Command](https://man7.org/linux/man-pages/man1/cat.1.html)
- [Linux `stat` Command](https://man7.org/linux/man-pages/man1/stat.1.html)
- [Linux `ln` Command](https://man7.org/linux/man-pages/man1/ln.1.html)