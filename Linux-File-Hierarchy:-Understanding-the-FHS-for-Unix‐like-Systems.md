# 🗂 Linux File Hierarchy Structure (FHS)

The **Linux File Hierarchy Structure (FHS)** or **Filesystem Hierarchy Standard** defines the directory structure and contents in Unix-like OS.  
It is maintained by the **Linux Foundation**.

---

## 🏠 / (Root)
- Primary hierarchy root of the filesystem.  
- Every file/directory starts from `/`.  
- Only **root user** can write here.  
- `/root` is the root user’s home directory (not the same as `/`).

![Root Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/31253e47-fc9a-48b9-b7cd-a3dd95297371)

---

## 📦 /bin
- Essential command binaries available for all users.  
- Required in single-user mode for basic operations.

![Bin Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/9b12a786-158b-4d12-be66-5543b8cbba33)

---

## 🔧 /boot
- Bootloader files: kernels, initrd, and boot config files.

![Boot Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/ce77ae20-fceb-4ab8-b6af-f39629469b9c)

---

## 💻 /dev
- Device files like `/dev/null`, terminals, USB devices.  
- Interface between hardware and OS.

![Dev Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/5cd54d10-57c0-47ff-9411-ee45a8356560)

---

## ⚙️ /etc
- Host-specific system-wide configuration files.  
- Contains startup/shutdown scripts & program configs.

![Etc Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/79ba7510-3943-45f8-ae0a-ba1fb57bb157)

---

## 🏡 /home
- Users’ home directories containing files & personal settings.

![Home Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/f354e11d-0cf3-43fb-bed7-d6cf7be1aa87)

---

## 📚 /lib
- Libraries essential for binaries in `/bin` and `/sbin`.

![Lib Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/e294c575-54c6-4329-922e-49b2a5e0e510)

---

## 💿 /media
- Mount points for removable media (CDs, USBs).

![Media Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/972446a0-92f3-4bb5-99ba-f5007676fd2a)

---

## 🗄 /mnt
- Temporary mount points for filesystems.

![Mnt Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/934062bb-65c2-4a21-a3aa-ac8dce48f5e7)

---

## 🧩 /opt
- Optional or third-party software packages.

![Opt Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/14d07205-6314-451b-8204-54e364e35a0b)

---

## 🛠 /sbin
- System binaries used by admins for maintenance tasks.

![Sbin Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/1d4de7bd-6bb4-4c2f-ad2f-4be8564d7927)

---

## 🌐 /srv
- Site-specific data served by system (web, version control, etc.).

![Srv Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/e24bc9fb-3a6e-4305-b831-933f9f0c7cda)

---

## 🕒 /tmp
- Temporary files cleared on reboot.

![Tmp Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/44c6c060-9635-4bef-b636-1d2a34231f7e)

---

## 🖥 /usr
- Secondary hierarchy for read-only user data.  
- Contains utilities, apps, libraries, docs.  
- `/usr/bin`: user binaries  
- `/usr/sbin`: admin binaries

![Usr Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/c8a11c8b-06ab-4ae3-8f69-901a1b2b038c)

---

## 📄 /proc
- Virtual filesystem for processes & kernel info.  
- Contains system resources & running process info.

![Proc Directory](https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/assets/95337825/2cdcdc96-4405-413b-acc1-aa3f41015673)

---

## ⚡ /run
- Temporary filesystem storing **volatile runtime data** (FHS v3.0+).

---

## ✅ Conclusion
Understanding the **Linux File Hierarchy Structure (FHS)** is crucial for:  

- Efficient **navigation & management**  
- Finding essential **files & configurations**  
- Working as a **sysadmin, developer, or Linux enthusiast**  

Mastering FHS helps you work **efficiently** in Linux environments.  

Happy exploring! 🚀

---

### 📚 References

1. [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/fhs.shtml)  
2. [Linux Filesystem Hierarchy](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)  
3. [Understanding the Linux Directory Structure](https://opensource.com/article/19/2/linux-directory-structure)  
4. [Linux Documentation](https://www.kernel.org/doc/html/latest/)
