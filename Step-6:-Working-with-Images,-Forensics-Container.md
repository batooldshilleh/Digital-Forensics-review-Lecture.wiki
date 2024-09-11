## Step 6: Working with Images, Forensics Container

This step covers creating disk images from a source drive and working with forensic images using various tools. You'll use tools like `dd`, `ewfacquire`, `guymaker`, `dcfldd`, and `dc3dd` to create and manage disk images. Additionally, you'll verify and mount EWF (Expert Witness Format) images using `ewfverify` and `ewfmount`.

### 1. Create Disk Images

#### Using `dd`

1. **Create an Image from `/dev/sda` and Save it to `/dev/sdb`:**

   Run the following command to create a disk image of `/dev/sda` and save it to `/dev/sdb`:

   ```bash
   sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress
   ```

   - `if=/dev/sda`: Input file (source drive).
   - `of=/dev/sdb`: Output file (destination drive).
   - `bs=4M`: Block size (4 Megabytes).
   - `status=progress`: Show progress of the operation.

#### Using `ewfacquire`

1. **Acquire an Image with `ewfacquire`:**

   Use `ewfacquire` to create an EWF image:

   ```bash
   sudo ewfacquire /dev/sda image_directory
   ```

   - `/dev/sda`: Source drive.
   - `image_directory`: Directory to store the EWF image.

#### Using `guymaker`

1. **Create an Image with `guymaker`:**

   Use `guymaker` to create a forensic image:

   ```bash
   sudo guymaker -i /dev/sda -o image_file
   ```

   - `-i /dev/sda`: Input drive.
   - `-o image_file`: Output image file.

#### Using `dcfldd`

1. **Create an Image with `dcfldd`:**

   Use `dcfldd` to create a disk image:

   ```bash
   sudo dcfldd if=/dev/sda of=image_file
   ```

   - `if=/dev/sda`: Input drive.
   - `of=image_file`: Output image file.

#### Using `dc3dd`

1. **Create an Image with `dc3dd`:**

   Use `dc3dd` to create a disk image:

   ```bash
   sudo dc3dd if=/dev/sda of=image_file
   ```

   - `if=/dev/sda`: Input drive.
   - `of=image_file`: Output image file.

### 2. Verify and Mount EWF Images

#### Using `ewfverify`

1. **Verify the EWF Image with `ewfverify`:**

   Run the following command to verify the integrity of the EWF image:

   ```bash
   ewfverify image_directory
   ```

   - `image_directory`: Directory containing the EWF image.

#### Using `ewfmount`

1. **Mount the EWF Image with `ewfmount`:**

   Mount the EWF image to access its contents:

   ```bash
   sudo ewfmount image_directory mount_point
   ```

   - `image_directory`: Directory containing the EWF image.
   - `mount_point`: Directory where the image will be mounted.

### References

- [dd Documentation](https://man7.org/linux/man-pages/man1/dd.1.html)
- [ewfacquire Documentation](https://libewf.org/)
- [guymaker Documentation](https://github.com/guymager/guymager)
- [dcfldd Documentation](https://sourceforge.net/projects/dcfldd/)
- [dc3dd Documentation](https://dc3dd.sourceforge.io/)
- [ewfverify Documentation](https://libewf.org/)
- [ewfmount Documentation](https://libewf.org/)
