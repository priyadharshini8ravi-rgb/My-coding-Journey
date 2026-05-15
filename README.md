students = {}

def add_student():
    roll_no = input("Enter Roll Number: ")
    
    if roll_no in students:
        print("Student already exists!")
        return

    name = input("Enter Student Name: ")
    age = input("Enter Age: ")
    course = input("Enter Course: ")

    students[roll_no] = {
        "Name": name,
        "Age": age,
        "Course": course
    }

    print("Student added successfully!\n")

def view_students():
    if not students:
        print("No student records found.\n")
        return

    print("\nStudent Records:")
    print("-" * 30)

    for roll_no, details in students.items():
        print(f"Roll No : {roll_no}")
        print(f"Name    : {details['Name']}")
        print(f"Age     : {details['Age']}")
        print(f"Course  : {details['Course']}")
        print("-" * 30)

def search_student():
    roll_no = input("Enter Roll Number to Search: ")

    if roll_no in students:
        details = students[roll_no]
        print("\nStudent Found:")
        print(f"Name   : {details['Name']}")
        print(f"Age    : {details['Age']}")
        print(f"Course : {details['Course']}\n")
    else:
        print("Student not found!\n")

def delete_student():
    roll_no = input("Enter Roll Number to Delete: ")

    if roll_no in students:
        del students[roll_no]
        print("Student deleted successfully!\n")
    else:
        print("Student not found!\n")

while True:
    print("===== Student Management System =====")
    print("1. Add Student")
    print("2. View Students")
    print("3. Search Student")
    print("4. Delete Student")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == '1':
        add_student()
    elif choice == '2':
        view_students()
    elif choice == '3':
        search_student()
    elif choice == '4':
        delete_student()
    elif choice == '5':
        print("Exiting program...")
        break
    else:
        print("Invalid choice! Please try again.\n")
attendence created
# Student Attendance Management System

attendance = {}

def add_student():
    name = input("Enter Student Name: ")

    if name in attendance:
        print("Student already exists!\n")
    else:
        attendance[name] = []
        print("Student added successfully!\n")

def mark_attendance():
    name = input("Enter Student Name: ")

    if name in attendance:
        status = input("Enter Attendance (P/A): ").upper()

        if status in ['P', 'A']:
            attendance[name].append(status)
            print("Attendance marked successfully!\n")
        else:
            print("Invalid input! Use P for Present or A for Absent.\n")
    else:
        print("Student not found!\n")

def view_attendance():
    if not attendance:
        print("No attendance records found.\n")
        return

    print("\nAttendance Records")
    print("-" * 30)

    for name, records in attendance.items():
        total = len(records)
        present = records.count('P')
        absent = records.count('A')

        print(f"Student Name : {name}")
        print(f"Records       : {records}")
        print(f"Present Days  : {present}")
        print(f"Absent Days   : {absent}")
        print(f"Total Classes : {total}")
        print("-" * 30)

while True:
    print("===== Attendance Management System =====")
    print("1. Add Student")
    print("2. Mark Attendance")
    print("3. View Attendance")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == '1':
        add_student()
    elif choice == '2':
        mark_attendance()
    elif choice == '3':
        view_attendance()
    elif choice == '4':
        print("Exiting program...")
        break
    else:
        print("Invalid choice! Please try again.\n")
