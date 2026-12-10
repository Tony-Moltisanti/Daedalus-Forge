# Lesson 11 — Discovering PowerShell Commands

**Programme:** Daedalus Forge — From Knowledge to Creation  
**Track:** A — Core Technical Knowledge  
**Phase:** 0 — Computing and Developer Foundations  
**Parent lesson:** 1.1 — Understanding Computers

## Learning objectives

Discover PowerShell commands, understand basic `Get-Command` output, use `Get-Help`, and explain modules and aliases.

## 1. Discover rather than memorise

PowerShell provides many commands. A useful skill is knowing how to discover a command and find out how it works. Two important discovery commands are `Get-Command` and `Get-Help`.

## 2. Get-Command

```powershell
Get-Command Get-Item
```

`Get-Command` searches for commands available to PowerShell. The practical returned information similar to:

```text
CommandType     Name       Version    Source
-----------     ----       -------    ------
Cmdlet          Get-Item   3.1.0.0    Microsoft.PowerShell.Management
```

The exact version and output can vary by installation.

| Field | Meaning |
|---|---|
| `CommandType` | The kind of command |
| `Name` | The command name |
| `Version` | Version information |
| `Source` | The module or source providing the command |

The output identified `Get-Item` as a cmdlet provided by `Microsoft.PowerShell.Management`.

## 3. Modules

A **PowerShell module** is a collection of related commands and other resources that adds functionality to PowerShell. The `Source` field can help identify the module associated with a command.

## 4. Get-Help

`Get-Help` requests documentation for a PowerShell command.

```powershell
Get-Help Get-Item -Examples
```

The `-Examples` parameter asks for usage examples. During the lesson, PowerShell reported that it could not find the complete local help files and displayed only partial help. It suggested `Update-Help` to download and install local help files, or `Get-Help Get-Item -Online` to view the online help topic. This was a limitation of the available local help files, not evidence that `Get-Item` was broken.

## 5. Aliases

An **alias** is an alternative name for a command.

```powershell
Get-Command gi
```

The practical returned an alias entry showing `gi` maps to `Get-Item`. Both names can invoke the same command.

## 6. Why use full command names while learning?

Short aliases can be convenient, but full command names are easier for beginners and other readers to understand. For example, `Get-Item .\practice-notes.md` is more self-explanatory than `gi .\practice-notes.md`. Prefer full command names in learning notes and scripts when clarity matters.

## Review questions

1. What does `Get-Command` do?
2. What does the `Source` field help identify?
3. What is a PowerShell module?
4. What does `Get-Help` do?
5. What does `-Examples` request?
6. What is an alias?
7. What alias was discovered for `Get-Item`?

## Answers

1. It discovers commands available to PowerShell.
2. The module or source providing the command.
3. A collection of related commands and resources.
4. It requests documentation for a command.
5. Examples of command usage.
6. An alternative name for a command.
7. `gi`.

## Key takeaways

- Use `Get-Command` to discover commands and `Get-Help` to request documentation.
- Modules group related functionality.
- Aliases are alternative command names.
- Full command names are usually clearer in learning material.
