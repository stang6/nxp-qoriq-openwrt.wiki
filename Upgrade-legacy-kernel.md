# How to Get the Kernel Package

1. Visit the official Linux kernel website:  
   https://www.kernel.org/

2. Download the tarball  
   Example:  
   `https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.14.336.tar.xz`

3. Verify checksum  
   ```bash
   sha256sum linux-4.14.336.tar.xz  

4. Expected output for example:  
   `0820fdb7971c6974338081c11fbf2dc869870501e7bdcac4d0ed58ba1f57b61c  linux-4.14.336.tar.xz`

5. Edit include/kernel-version.mk  

   a. Update kernel version  
      `LINUX_VERSION-4.14 = .336`  

   b. Update kernel hash  
      `LINUX_KERNEL_HASH-4.14.336 = 0820fdb7971c6974338081c11fbf2dc869870501e7bdcac4d0ed58ba1f57b61c`  

6. Prepare kernel build environment  
   `make target/linux/{clean,prepare} package/index -j1 V=sc`  


