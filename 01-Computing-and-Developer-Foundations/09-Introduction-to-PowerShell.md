# Lesson 9 — Introduction to PowerShell

**Programme:** Daedalus Forge — From Knowledge to Creation  
**Track:** A — Core Technical Knowledge  
**Phase:** 0 — Computing and Developer Foundations  
**Parent lesson:** 1.1 — Understanding Computers

## Learning objectives

Explain terminal and shell, define PowerShell, recognise a cmdlet, and understand the Verb-Noun naming pattern and parameters.

## 1. Terminal and shell

A **terminal** is the application or environment through which a user accesses a command-line shell. A **shell** is a program that accepts and interprets commands, then requests the corresponding operations. Examples of shells include PowerShell, Bash and Zsh.

The terminal is where you interact; the shell is the program interpreting your commands.

## 2. PowerShell

PowerShell is a command-line shell and scripting language developed by Microsoft. It can be used to navigate directories, manage files, inspect system information, automate tasks and administer systems. PowerShell is available on Windows and also has versions for other operating systems.

## 3. Cmdlets

Many PowerShell commands are called **cmdlets**. Cmdlets commonly follow this naming pattern:

```text
Verb-Noun
```

Examples:

| Cmdlet | General purpose |
|---|---|
| `Get-Location` | Retrieve current location |
| `Get-ChildItem` | Retrieve items in a directory |
| `Set-Location` | Change location |
| `New-Item` | Create an item |
| `Get-Content` | Read content |

The verb describes the action; the noun describes the target or type of information.

## 4. Parameters

A **parameter** provides additional information or instructions to a command.

```powershell
Get-ChildItem -Path .\00-Learning-Roadmap
```

- `Get-ChildItem` is the command.
- `-Path` is the parameter.
- `./00-Learning-Roadmap` is the value supplied to that parameter.

Parameters let you control what a command acts on or how it behaves.

## 5. The prompt and working directory

A PowerShell prompt often displays the current working directory, for example:

```text
PS C:\Users\Contessina\Documents\Daedalus-Forge>
```

The displayed path tells you where relative paths will be interpreted from, unless a command uses another location.

## Review questions

1. What is a terminal?
2. What is a shell?
3. What is PowerShell?
4. What is a cmdlet?
5. What is the common cmdlet naming pattern?
6. In `Get-ChildItem -Path .`, which part is the parameter?

## Answers

1. An application or environment used to access a command-line shell.
2. A program that interprets commands.
3. A command-line shell and scripting language.
4. A PowerShell command.
5. Verb-Noun.
6. `-Path`.

## Key takeaways

- A terminal provides access to a shell; a shell interprets commands.
- PowerShell is a shell and scripting language.
- Cmdlets commonly use Verb-Noun names.
- Parameters provide additional information to commands.
