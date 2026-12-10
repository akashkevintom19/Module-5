# Hierarchical Inheritance in Python
```
class Details:
    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))


class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def showEmployee(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def showPatient(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


e = Employee()
e.getEmployeeDetails()

p = Patient()
p.getPatientDetails()

e.showEmployee()
p.showPatient()
```
## Sample Output

```
Enter name: Arun
Enter age: 30
Enter employee ID: E101
Enter department: IT
Enter name: Priya
Enter age: 25
Enter patient ID: P201
Enter disease: Fever

Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: IT

Patient Details
Name: Priya
Age: 25
Patient ID: P201
Disease: Fever
```
