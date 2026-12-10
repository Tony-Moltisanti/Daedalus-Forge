# Lesson 7 — File Systems and File Paths

**Programme:** Daedalus Forge — From Knowledge to Creation  
**Track:** A — Core Technical Knowledge  
**Phase:** 0 — Computing and Developer Foundations  
**Parent lesson:** 1.1 — Understanding Computers

## Learning objectives

Explain what a file system does, recognise NTFS, FAT32 and ext4, and distinguish absolute from relative paths.

## 1. File systems

A **file system** is a method an operating system uses to organise and manage information on a storage device. It provides a structure for storing and locating files and directories.

## 2. Common file systems

| File system | Common association |
|---|---|
| NTFS | Windows |
| FAT32 | Removable storage and compatibility |
| ext4 | Linux |

**NTFS** is commonly used by Windows and supports features such as permissions, large files and journaling. **FAT32** is an older file system often found on removable storage; one limitation is its maximum individual file size of approximately 4 GiB minus 1 byte. **ext4** is widely used in Linux environments.

A file system is not the same thing as a folder. The file system provides the overall method for organising stored information; folders are directories within that structure.

## 3. File paths

A **file path** identifies the location of a file or folder. Example:

```text
C:\Users\Contessina\Documents\Daedalus-Forge\README.md
```

## 4. Absolute paths

An **absolute path** identifies a location from the root of a file system or volume. It does not depend on the current working directory.

## 5. Relative paths

A **relative path** identifies a location in relation to the current working directory. If the current directory is the Daedalus Forge project root, `README.md` or `./README.md` identifies the README in that directory.

## 6. Path symbols

| Symbol | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `./` or `.\` | A relative path beginning at the current directory |

In PowerShell, `Set-Location ..` moves to the parent directory.

## 7. Why paths matter

Developers use paths to locate source code, configuration files, documentation, database files, images and project folders. Understanding the current directory is especially important when using relative paths in a terminal.

## Review questions

1. What is a file system?
2. Which file system is commonly associated with Windows?
3. Which file system is widely used in Linux?
4. What is an absolute path?
5. What is a relative path?
6. What do `.` and `..` mean?

## Answers

1. A method an OS uses to organise and manage stored information.
2. NTFS.
3. ext4.
4. A path identifying a location from the file system or volume root.
5. A path interpreted in relation to the current working directory.
6. `.` means current directory; `..` means parent directory.

## Key takeaways

- File systems organise stored information.
- NTFS, FAT32 and ext4 are examples of file systems.
- Absolute paths identify locations from a root; relative paths depend on the current working directory.
