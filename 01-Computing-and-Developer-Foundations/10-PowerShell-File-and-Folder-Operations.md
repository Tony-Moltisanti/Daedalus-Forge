# Lesson 10 — PowerShell File and Folder Operations

**Programme:** Daedalus Forge — From Knowledge to Creation  
**Track:** A — Core Technical Knowledge  
**Phase:** 0 — Computing and Developer Foundations  
**Parent lesson:** 1.1 — Understanding Computers

## Learning objectives

Display the current directory, list and navigate folders, create a folder and file, write/read/append content, and inspect basic file metadata.

## 1. Before running commands

PowerShell commands can affect real files and folders. Check your current location before creating or changing anything. Use a dedicated practice folder and avoid experimenting with unfamiliar commands in important project directories.

## 2. Get-Location — show the current directory

```powershell
Get-Location
```

This displays the current working directory: the location PowerShell is currently using.

## 3. Get-ChildItem — list directory contents

```powershell
Get-ChildItem
Get-ChildItem .\00-Learning-Roadmap
```

The first command lists items in the current directory. The second inspects the roadmap folder without navigating into it.

## 4. Set-Location — change directory

```powershell
Set-Location .\00-Learning-Roadmap
Set-Location ..
```

The first command changes to the roadmap folder. The second moves to its parent directory. Use `Get-Location` to confirm where you are.

## 5. New-Item — create a folder

```powershell
New-Item -ItemType Directory -Name CLI-Practice
```

`New-Item` creates an item; `-ItemType Directory` specifies a directory; `-Name` supplies its name.

## 6. New-Item — create a file

After navigating into the practice folder:

```powershell
New-Item -ItemType File -Name practice-notes.md
```

This creates an empty Markdown file.

## 7. Set-Content — write content

```powershell
Set-Content -Path practice-notes.md -Value "My first PowerShell file."
```

This writes content to the file. **Important:** when the target file already exists, `Set-Content` replaces its existing content.

## 8. Get-Content — read content

```powershell
Get-Content .\practice-notes.md
```

This displays the file's contents.

## 9. Add-Content — append content

```powershell
Add-Content -Path practice-notes.md -Value "I am learning command-line interfaces."
```

This adds another line without replacing the existing content. The practical file contained:

```text
My first PowerShell file.
I am learning command-line interfaces.
```

## 10. Get-Item — inspect an item

```powershell
Get-Item .\practice-notes.md
```

This retrieves information about the file itself. Typical output includes `Name`, `Length` (size in bytes), `LastWriteTime`, `FullName` and `Mode`. During the practical, the file was reported as 67 bytes.

## 11. Command comparison

| Command | What it does |
|---|---|
| `Get-Location` | Shows the current directory |
| `Get-ChildItem` | Lists directory contents |
| `Set-Location` | Changes the current directory |
| `New-Item` | Creates an item |
| `Set-Content` | Writes or replaces file contents |
| `Get-Content` | Reads file contents |
| `Add-Content` | Appends file contents |
| `Get-Item` | Retrieves item information |

## 12. Safe practice checklist

1. Check the current directory with `Get-Location`.
2. Check the target with `Get-ChildItem` or `Get-Item`.
3. Understand whether the command creates, replaces or appends.
4. Confirm the path and filename.
5. Avoid destructive commands until you understand their effects.

## Review questions

1. Which command shows the current directory?
2. Which command lists files and folders?
3. How do you move to the parent directory?
4. Which command creates a directory?
5. What is the difference between `Set-Content` and `Add-Content`?
6. Which command reads file contents?
7. Which command retrieves file metadata?

## Answers

1. `Get-Location`.
2. `Get-ChildItem`.
3. `Set-Location ..`.
4. `New-Item -ItemType Directory`.
5. `Set-Content` writes or replaces content; `Add-Content` appends content.
6. `Get-Content`.
7. `Get-Item`.

## Key takeaways

- Confirm your working directory before using relative paths.
- Use `Get-ChildItem` to inspect a folder and `Set-Location` to navigate.
- Use `New-Item` to create files and folders.
- Understand the difference between replacing, appending and reading file contents.
