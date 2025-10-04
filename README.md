# Student-grade-management-system
# Initialising dictionary
student_grades = {}

# Add a new student
def add_student(name, grade):
    student_grades[name] = grade
    print(f"Added {name} with {grade}")

# Update a student
def update_student(name, grade):
    if name in student_grades:
        student_grades[name] = grade
        print(f"{name}'s marks updated to {grade}")
    else:
        print(f"{name} is not found!")

# Delete a student
def delete_student(name):
    if name in student_grades:
        del student_grades[name]
        print(f"{name} has been successfully deleted")
    else:
        print(f"{name} is not found!")

# View all students
def display_all_students():
    if student_grades:
        print("\n--- Student Records ---")
        for name, grade in student_grades.items():
            print(f"{name} : {grade}")
    else:
        print("No students found/added")

# View a specific student
def display_student(name):
    if name in student_grades:
        print(f"\n--- Student Details ---")
        print(f"{name} : {student_grades[name]}")
    else:
        print(f"{name} is not found!")

# Main program
def main():
    while True:
        print("\n Student Grades Management System")
        print("1. Add Student")
        print("2. Update Student")
        print("3. Delete Student")
        print("4. View All Students")
        print("5. View Specific Student")
        print("6. Exit")
        
        try:
            choice = int(input("Enter your choice = "))
        except ValueError:
            print("Please enter a valid number (1-6)")
            continue

        if choice == 1:
            name = input("Enter student name = ")
            try:
                grade = int(input("Enter student grade = "))
                add_student(name, grade)
            except ValueError:
                print("Grade must be a number!")
        elif choice == 2:
            name = input("Enter student name = ")
            try:
                grade = int(input("Enter new grade = "))
                update_student(name, grade)
            except ValueError:
                print("Grade must be a number!")
        elif choice == 3:
            name = input("Enter student name = ")
            delete_student(name)
        elif choice == 4:
            display_all_students()
        elif choice == 5:
            name = input("Enter student name to view = ")
            display_student(name)
        elif choice == 6:
            print("Closing the program...")
            break
        else:
            print("Invalid choice! Please enter a number from 1-6.")

# Run the program
if __name__ == "__main__":
    main()
