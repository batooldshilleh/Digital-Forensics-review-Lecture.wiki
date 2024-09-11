## Step 8: Hashing and Carving

In this step, you will use various tools for hashing and carving to ensure the integrity of your disk images and recover files from them. The tools covered are `hashdeep`, `foremost`, and `scalpel`.

### 1. Hashing with `hashdeep`

`hashdeep` is used to compute and verify hashes for your disk images to ensure their integrity.

1. **Create and Verify Hashes:**

   Run the following command to generate a hash for your image file:

   ```bash
   hashdeep -r -c md5,sha256 image_file > hashes.txt
   ```

   - `-r`: Recursive operation.
   - `-c md5,sha256`: Compute MD5 and SHA-256 hashes.
   - `image_file`: Path to your disk image.
   - `hashes.txt`: File to store the hashes.

   To verify the integrity of the image using the created hashes, run:

   ```bash
   hashdeep -r -v -k hashes.txt image_file
   ```

   - `-v`: Verify the hashes.
   - `-k hashes.txt`: Use the previously created hash file.

### 2. Carving with `foremost`

`foremost` is a file carving tool used to recover files from disk images based on file signatures.

1. **Recover Files:**

   Use the following command to carve files from the disk image:

   ```bash
   foremost -i image_file -o output_directory
   ```

   - `-i image_file`: Input image file.
   - `-o output_directory`: Directory where recovered files will be saved.

### 3. Carving with `scalpel`

`scalpel` is another file carving tool that recovers files based on patterns and headers.

1. **Recover Files:**

   Run the following command to carve files from the disk image:

   ```bash
   scalpel image_file -o output_directory
   ```

   - `image_file`: Input image file.
   - `-o output_directory`: Directory where recovered files will be saved.


### References

- [hashdeep Documentation](https://sourceforge.net/projects/hashdeep/)
- [foremost Documentation](https://foremost.sourceforge.net/)
- [scalpel Documentation](https://github.com/sleuthkit/scalpel)