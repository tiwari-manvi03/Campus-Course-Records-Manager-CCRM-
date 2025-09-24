Name: Manvi Tiwari
Registration Number: 24BCE11398




Campus Course & Records Manager (CCRM)
1. Project Overview
The Campus Course & Records Manager (CCRM) is a console-based Java application designed to handle essential academic administrative tasks for an educational institute. It provides functionalities for managing student records, course catalogs, and enrollments. The application is built entirely in Java SE and demonstrates core object-oriented programming principles, modern Java features like the Stream and NIO.2 APIs, and fundamental design patterns.

Core Features:

Student Management: Add, list, and view student profiles and academic transcripts.

Course Management: Maintain a catalog of courses, including details like course code, title, and assigned instructor.

Enrollment System: Enroll students into courses with business logic validations, such as checking for credit limits.

Data Utilities: Export records to CSV files and create timestamped backups of all exported data.

2. Usage and Sample Data
Prerequisites
Java Development Kit (JDK) 11 or newer.

How to Run
Navigate to the root directory of the project.

Compile all the Java source files into an out directory:

javac -d out edu/ccrm/cli/Main.java edu/ccrm/config/*.java edu/ccrm/domain/*.java edu/ccrm/exception/*.java edu/ccrm/io/*.java edu/ccrm/service/*.java edu/ccrm/util/*.java

Run the application from the output directory:

java -cp out edu.ccrm.cli.Main

Sample Data
The application is pre-populated with initial data for students and courses in the Main.java file. A test-data folder with sample CSV files can be used for the import functionality.

3. Java Platform Explained
Evolution of Java
JDK 1.0 (1996): The initial release that introduced the "Write Once, Run Anywhere" philosophy.

J2SE 5.0 (2004): A major update that added Generics, Enums, Annotations, and the for-each loop.

Java SE 7 (2011): Introduced Strings in switch statements, try-with-resources for automatic resource management, and the NIO.2 file system API.

Java SE 8 (2014): A landmark release that brought Lambda Expressions, the Stream API for data processing, and a modern Date/Time API.

Java SE 11 (2018): The second Long-Term Support (LTS) release, which introduced the var keyword for local-variable type inference.

Java SE 17 (2021): The latest LTS release, bringing enhancements like Sealed Classes for more control over inheritance.

Java Platform Editions at a Glance
Edition

Full Name

Purpose

Java SE

Standard Edition

For developing desktop, server, and console applications. It is the core Java platform.

Java EE

Enterprise Edition

Built on Java SE, it's for building large-scale, web-based, enterprise applications.

Java ME

Micro Edition

A lightweight subset of Java SE for resource-constrained devices like mobile phones and embedded systems.

Java Architecture: JDK vs JRE vs JVM
The Java architecture consists of three core components that work together to compile and run a Java program.

JVM (Java Virtual Machine): The foundation of the Java platform. It's an abstract machine that provides the runtime environment in which Java bytecode can be executed. It is responsible for converting bytecode into machine-specific code.

JRE (Java Runtime Environment): A software package that contains what is required to run a Java program. It includes an implementation of the JVM and the Java Class Library.

JDK (Java Development Kit): A superset of the JRE. It contains everything in the JRE, plus the development tools necessary to create and compile Java programs, such as the compiler (javac).

4. Setup and Screenshots
A. Java Installation on Windows
Download the JDK installer from an official source like Oracle or OpenJDK.

Run the installer and follow the setup wizard.

Set the JAVA_HOME environment variable to your JDK installation path.

Add the JDK's bin directory to your system's Path variable.

Verify the setup by opening a command prompt and running java -version.

JDK Installation Verification:

![alt text](<Screenshot (6).png>)

B. Project Setup in Eclipse IDE
Open Eclipse and go to File > New > Java Project.

Enter a project name (e.g., CCRM_Application) and select the appropriate JRE.

Create the required packages (e.g., edu.ccrm.cli) by right-clicking the src folder.

Add the .java files to their respective packages.

Right-click Main.java and select Run As > Java Application.
VS Code Project Setup:

![alt text](image.png)

C. Application in Action
Main Menu and Sample Operations:

![alt text](image-1.png)

Exports and Backups Folder Structure:

![alt text](image-2.png)

5. Technical Requirements Mapping
Syllabus Topic

File / Class / Method Where Demonstrated

Packages

Project organized into edu.ccrm.domain, service, io, cli, etc.

Encapsulation

Person.java, Student.java (private fields with public getters).

Inheritance

Student and Instructor classes extend the abstract Person class.

Abstraction

Person.java is an abstract class with an abstract method getProfile().

Polymorphism

A Person reference can hold Student or Instructor objects.

super Keyword

Student.java constructor calls super(id, fullName, email).

Interface

IService.java defines a contract implemented by StudentService.

Static Nested Class

Course.java contains the static nested Builder class.

Inner Class

Student.java contains the non-static inner Transcript class.

Enums with Fields

Grade.java defines enum constants with associated gradePoint values.

Builder Pattern

Course.java uses the Builder pattern in Main.java's setupInitialData().

Singleton Pattern

AppConfig.java ensures a single instance for application configuration.

Custom Exceptions

DuplicateEnrollmentException.java, MaxCreditLimitExceededException.java.

Exception Handling

Main.java uses a try-catch block in manageStudents() for enrollments.

NIO.2 API

BackupService.java uses Path and Files.walk to create backups.

Streams API

EnrollmentService.java uses a stream pipeline to calculate total credits.

Date/Time API

BackupService.java uses LocalDateTime for creating timestamped folder names.

Recursion

RecursiveFileUtils.java uses recursion via Files.walk to calculate directory size.

6. Additional Notes
Enabling Assertions
Assertions are used in this project to check for internal invariants (e.g., ensuring credit totals are non-negative). They are disabled by default. To enable them, use the -ea flag when running the application:

java -cp out -ea edu.ccrm.cli.Main

Error vs. Exception
Error: Represents critical, unrecoverable problems that an application should not try to handle (e.g., OutOfMemoryError).

Exception: Represents recoverable conditions that an application can and should handle.

Checked Exceptions: Must be handled in the code (e.g., IOException).

Unchecked Exceptions: Do not need to be explicitly handled, often indicating a programming bug (e.g., NullPointerException).
