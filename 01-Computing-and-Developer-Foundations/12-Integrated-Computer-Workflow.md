# Lesson 12 — Integrated Computer Workflow

**Programme:** Daedalus Forge — From Knowledge to Creation  
**Track:** A — Core Technical Knowledge  
**Phase:** 0 — Computing and Developer Foundations  
**Parent lesson:** 1.1 — Understanding Computers

## Learning objectives

Explain how hardware, software and the operating system cooperate; describe opening and saving a project document; and connect the lesson's concepts to software development.

## 1. Why this lesson matters

The earlier lessons introduced hardware and software, CPU, RAM and storage, operating systems, files and paths, command-line and graphical interfaces, and PowerShell. Developers need to understand how these parts work together rather than treating them as unrelated facts.

## 2. Opening the Daedalus Forge project

The project used during the practical was located at:

```text
C:\Users\Contessina\Documents\Daedalus-Forge
```

When opening it through File Explorer:

1. **Input:** You use the keyboard and mouse to navigate.
2. **Operating system:** Windows manages the request and access to the folder.
3. **Storage:** The storage device provides saved directory and file information.
4. **RAM:** The system uses working memory for information and programs currently needed.
5. **CPU:** The processor executes instructions required by Windows and the application.
6. **Output:** The monitor displays the folders and files.

This is a simplified explanation. Many lower-level operations happen behind the scenes.

## 3. Opening README.md in an editor

Suppose you open `README.md` in Visual Studio Code. Windows manages the application and file access; storage provides the saved file; RAM holds working information used by the editor; the CPU executes application instructions; the monitor displays the document; and the keyboard and mouse allow you to edit it. When you save, the updated contents are written back to storage.

This connects applications, files, operating-system services and hardware.

## 4. Using PowerShell instead of File Explorer

You can inspect the same project through a command-line interface:

```powershell
Get-ChildItem
```

PowerShell interprets the command and requests information about the current directory. The operating system performs the required file-system operations and PowerShell displays the result. You are using a different interface to interact with the same computer.

## 5. Role of each part

| Part | Responsibility |
|---|---|
| Hardware | Provides physical computing resources |
| Operating system | Manages computer resources |
| CPU | Executes instructions |
| RAM | Holds actively used information |
| Storage | Retains files and programs |
| Applications | Help users perform particular tasks |
| GUI | Provides graphical interaction |
| CLI | Provides command-based interaction |
| Shell | Interprets commands |
| File system | Organises stored information |

## 6. What is a README?

A `README` is an introductory document for a project or repository. It commonly explains what the project is, why it exists, what it contains, how it is organised, how to get started and its current status.

The Daedalus Forge README introduces the programme, its learning areas, industry coverage and learning approach. A README helps someone understand a repository without inspecting every file first.

**Documentation principle:** Project documentation should reflect the actual state of the project. If a roadmap has been created, the README's progress section should not continue to describe it as unfinished.

## 7. Practical record

The following work was completed during the integrated practical:

- Returned from `CLI-Practice` to the project root using `Set-Location ..`.
- Confirmed the current directory using `Get-Location`.
- Inspected the project root using `Get-ChildItem`.
- Identified the roadmap folder, practice folder and README file.
- Read the README using `Get-Content .\README.md`.

The project root contained:

```text
Daedalus-Forge/
├── 00-Learning-Roadmap/
├── CLI-Practice/
└── README.md
```

The `CLI-Practice` folder was created for temporary exercises during this lesson. It is not an official curriculum folder.

## 8. Final knowledge assessment

The five-question assessment for the parent lesson was completed with a result of **5/5**. It tested:

1. RAM as temporary working memory.
2. SSD/HDD as long-term storage.
3. Operating-system responsibilities.
4. CLI versus GUI.
5. How the OS, storage, RAM and CPU cooperate when an application runs.

All five answers were correct.

## Review questions

1. What happens when you open a project folder in File Explorer?
2. What is RAM doing when a document is open?
3. What happens when you save an edited document?
4. How does PowerShell differ from File Explorer?
5. What is the purpose of a README?
6. Why should project documentation reflect the current project state?

## Answers

1. The OS manages the request, storage provides directory information, programs use RAM and CPU resources, and the display presents the result.
2. RAM holds working information currently needed by the editor and system.
3. The updated contents are written back to storage.
4. PowerShell provides command-based interaction; File Explorer provides graphical interaction.
5. It introduces a project and explains its purpose, contents and how to get started.
6. Outdated documentation can mislead users and developers about what has actually been completed.

## Key takeaways

- Computer components cooperate to run applications.
- The OS manages access to hardware and files.
- RAM supports active work; storage retains saved information.
- GUI and CLI are different ways to interact with the same computer.
- PowerShell can inspect and manage a software project.
- A README helps people understand a repository and should stay accurate.

## Parent lesson completion record

**Parent lesson:** 1.1 — Understanding Computers: What They Are and How They Work  
**Topics covered:** Completed  
**PowerShell practicals:** Completed  
**Knowledge assessment:** 5/5  
**Documentation:** Prepared as individual lesson files for review and repository addition.
