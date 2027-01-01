# Week 01 — Weekly Task

## Linux Fundamentals & Development Environment

**Student:** Mohammed Jafar Abu Al Asal

**Environment:** Ubuntu 22.04.5 LTS (instructor-approved) on VMware Workstation.

## Objective
Create and document a directory structure for a ROS 2 workspace using the Linux terminal.

## Commands Used

| Command | Purpose |
| --- | --- |
| `mkdir -p ~/ros2_workspace/{src,logs,config}` | Create the workspace folders. |
| `printf` | Write the required workspace README. |
| `echo` | Write the configuration notes. |
| `sudo apt install tree` | Install the tree utility. |
| `tree ~/ros2_workspace` | Display the directory structure. |
| `tree ~/ros2_workspace > ~/workspace_structure.txt` | Save the tree output to a text file. |
| `cat` | Display and verify file contents. |

## 1. Workspace Structure

```
/home/moj/ros2_workspace
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src

3 directories, 2 files
```

[View the saved terminal output](workspace_structure.txt)

## 2. Workspace README

Required template content:

```
# ROS 2 Workspace
This workspace is prepared for ROS 2 development.
- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
```

The template was reproduced as requested. My actual VM uses Ubuntu 22.04.5 LTS.

## 3. Configuration Notes

```
Configuration files will be placed here.
```

## 4. Terminal Screenshot

![Tree output](screenshots/tree-output.png)

## Self-Validation Checklist

- [x] Workspace tree contains three directories and two files.
- [ ] Workspace README and setup notes verified with `cat`.
- [ ] Saved tree output verified with `cat`.
- [ ] Terminal screenshot uploaded and visible.
- [x] Public course repository created.
- [ ] Weekly folder files checked in a private browser window.
- [ ] Files and screenshot checked for sensitive information.
- [ ] Week 01 link submitted through Google Classroom.
