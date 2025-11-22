Contract Claim System

A desktop-based application designed to simplify, automate, and track monthly contract claims submitted by lecturers and processed by managers, coordinators, and HR.
The system improves accuracy, reduces manual errors, and streamlines the approval workflow.

Features
Lecturer Functions

Submit monthly contract claim

Enter sessions, hours, and descriptions

Automatic total calculation

Validation for:

Empty fields

Negative numbers

Letters in numeric fields

Manager / Coordinator Functions

Review lecturer claims

Approve or reject claims

Add comments when rejecting

Automated workflow routing

HR Functions

Final claim verification

Generate invoice for payment

Export claim details

Automation

Auto-calculation of totals

Auto-check warnings (e.g., missing fields)

Automatic workflow progression

Invoice generation

System Architecture
UML Diagrams

Class Diagram

Use Case Diagram

ContractClaimSystem/
│
├── Models/
├── ViewModels/
├── Views/
├── Services/
├── Resources/
├── App.xaml
└── MainWindow.xaml
Improvements from Lecturer Feedback

Streamlined interface layout

Improved navigation and button consistency

Added validation pop-ups for incorrect inputs

Enhanced automation for better workflow clarity

Updated color scheme and responsiveness

Added invoice export feature
Technologies Used

C#

WPF (XAML)

MVVM Architecture

.NET

Git / GitHub
How to Run the Project

Clone the repository:

git clone https://github.com/<your-username>/ContractClaimSystem.git


Open the solution in Visual Studio.

Restore NuGet packages if necessary.

Run the application.
