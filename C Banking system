# C_Student_Record_System

**Student Record System using C language and a Singly Linked List.**

## 1. What This Project Is

A menu-driven, console-based Student Record Management System written in C. It runs in a terminal window and lets you manage a class list of students.

The C Student Record Management System is a simple console application developed using the C programming language. It is designed to maintain and organize student information through a menu-driven interface.

The program uses a **Singly Linked List** to store student records. Each record contains a student's roll number, name, and percentage.

Roll numbers are assigned automatically, beginning with 101. The application also provides file handling to preserve student information between program executions.

## 2. What Can This Program Do?

- Add new student records (roll numbers are automatically generated starting from `101`).
- Display all records in a table (`Roll No`, `Name`, `Percentage`).
- Modify a student's name or percentage.
- Delete a record by roll number or student name, with confirmation.
- Sort records by name (`A–Z`) or percentage (highest first) without changing the stored list order.
- Display records in reverse order (newest first).
- Save records to a text file so data persists across program executions.

## 3. Understanding the Main Menu

Each student record stores a roll number, name, and percentage. Previously saved records load automatically when the program starts.

```text
*********************************************************
*              STUDENT RECORD MANAGEMENT SYSTEM         *
*********************************************************
* [A] Add New Student Record                            *
* [D] Delete Student Record                             *
* [M] Modify Student Record                             *
* [S] Show All Student Records                          *
* [T] Sort Student Records                              *
* [R] Reverse Student Records                           *
* [V] Save Records                                      *
* [E] Exit Program                                      *
*********************************************************
```

### A. Adding a Student

The Add option is used to register a new student.

- The program generates the next available roll number automatically.
- The user enters the student's name.
- The user provides the percentage obtained by the student.
- The percentage must be within the range of 0 to 100.
- After adding a record, the program asks whether another student should be added.
- The roll number starts at 101 and increases with every new record.

### B. Removing a Student

The Delete option provides two ways to identify a student:

```text
*******************************************************
*                 DELETE STUDENT RECORD                *
*******************************************************
* [R] Delete Using Roll Number                         *
* [N] Delete Using Student Name                        *
* [B] Return to Main Menu                              *
*******************************************************
```

**Delete Using Roll Number**

Enter the student's roll number. If the record exists, the program displays it and asks for confirmation before deletion.

**Delete Using Student Name**

Enter the student's name to search for the record. The search is not case-sensitive, so uppercase and lowercase letters are treated equally.

**Return to Main Menu**

Choose `B` to leave the Delete menu without making any changes.

### C. Updating Student Information

The Modify option first asks how the student should be located.

```text
*******************************************************
*                MODIFY STUDENT RECORD                 *
*******************************************************
* [R] Find by Roll Number                              *
* [N] Find by Student Name                             *
* [B] Return to Main Menu                              *
*******************************************************
```

After finding the student, the program displays the available modification choices:

```text
*******************************************************
*               STUDENT UPDATE OPTIONS                 *
*******************************************************
* [N] Change Student Name                              *
* [P] Change Percentage                                *
* [B] Go Back                                          *
*******************************************************
```

The user can update either the name or percentage.

Before applying a modification, the program asks for confirmation. Selecting `N` cancels the proposed change.

**Note:** A student's roll number cannot be modified because it is assigned automatically.

### D. Displaying All Students

The Display option presents the available student records in a structured table.

**Example:**

|     Roll No |     Student Name |     Percentage     |
|    :--------|    :-------------|    -----------:    |
|     101     |     Prabhu       |     91.50%         |

**Total Records: 1**

If the linked list does not contain any student records, the program displays a message indicating that no records are available.

### E. Arranging Student Records

The Sort option provides two different arrangements:

```text
*******************************************************
*                 SORT STUDENT RECORDS                 *
*******************************************************
* [N] Arrange by Student Name                          *
* [P] Arrange by Percentage                            *
* [B] Return to Main Menu                              *
*******************************************************
```

**By Name:** Arranges student names alphabetically from A to Z.

**By Percentage:** Arranges students from the highest percentage to the lowest.

The sorting operation changes only the displayed arrangement. The original linked-list order remains unchanged.

### F. Displaying Records in Reverse

The Reverse option displays student records in the opposite order.

The most recently added student appears first, followed by the earlier records.

This operation is for displaying records and does not change their original stored order.

## 4. Saving and Exiting the Application

### Saving Student Information

The Save option stores all current student records in a text file named:

`student.txt`

The program displays a success message after saving the records.

Users can select this option whenever they want to save their latest changes.

### Exit Confirmation

Before closing the application, the program provides three choices:

```text
*******************************************************
*                  EXIT CONFIRMATION                   *
*******************************************************
* [S] Save Changes and Exit                            *
* [E] Exit Without Saving                              *
* [C] Cancel and Return                                *
*******************************************************
```

| Choice | Action |
|:------:|:-------|
| S | Saves the records and closes the application. |
| E | Closes the application without saving recent changes. |
| C | Cancels the exit operation and returns to the main menu. |

This gives the user control over whether the latest changes should be saved before exiting.
