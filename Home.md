- Introduction: 

Team Members:

Makaela Wallace 816018659

Ryan Harris 816021062

Zion Haye 816020871



Project Scope: 
Students upload assignment files to the myElearning platform as PDF files. Lecturers download students’ assignment files from myElearning, and the platform renames the files according to the following convention (1): 
randomMyElearningCode1-randomMyElearningCode2_Name1_Name2_studentOriginalFilename_randomMyElearningCode3_randomMyElearningCode4.pdf . 
Lecturers can only upload assignment feedback files to myElearning if the PDF file is renamed to conform to the following convention (2): 
Name1 Name2_CCCCCC_assignsubmission_file_NNNNNN.pdf
This project intends to solve this problem, by designing a solution that takes a set of PDF assignment files with the first naming convention and rename all according to the second naming convention that would be accepted by myElearning for upload. This covers the basic file renaming scenario, where extraction of name/ID from consistent file name format is required. Two other scenarios covered are files that require no name extraction (or possibly renaming) and files that require extraction of name/ID from random file name format.

This solution would also provide a list of students with missing assignment files. This project would use a CSV file containing student information such as name and ID number to gather any necessary data that was missing from the student’s original PDF assignment filename. The PDF files would be renamed using information from the original PDF filenames and student information extracted from the csv file. Once the PDFs have been renamed, they will be placed into a different folder.

Each file would be matched to the relative student using the students’ names/IDs gathered from the csv file and the current name of the file. If a file cannot be matched to a student because the original filename excluded both the student’s ID and name, then this student would be included in a list of missing submission files and the original file would not be renamed. If a student listed in the csv file is not matched to any assignment file, then they would be added to the list of missing submission files. This solution should be able to locate and process PDF files, and rename one or more PDF files.

This solution would be considered a success if it outputs a collection of renamed feedback files (PDFs) conforming to the file naming convention that would be accepted by myElearning for upload, and outputs an additional list of missing submission files. The collection of renamed files should be placed in a new folder. The list of missing submission files according to the csv student list would be compiled in a new file and placed in a separate folder. Some of our assumptions are that students can only submit one file per assignment, the csv file only contains students currently in the course, only one feedback file is made for one student and that there are no students with only one name.

Purpose:
Individually/manually renaming every feedback file to conform to this convention is a time consuming and error-prone process, which can result in untimely feedback from lecturers. In addition, this inefficient process may resultantly deter lecturers from providing feedback files for students’ assignments, which hinders a crucial part of the learning process. It is important to improve the efficiency of uploading feedback files to myElearning in order to enhance students’ and lecturers’ e-learning experience at UWI. 



- Analysis: 

Major Use Cases: 
A teacher places a CSV file and a set of PDF assignment files to be renamed which are placed in a “filesToRename” folder that is located within a folder named “lib”.
The CSV contains data for 50 students and there are 40 PDFs to rename. 40 of these PDFs filenames are valid.
The teacher runs the program and the system outputs a collection of 40 renamed feedback files (PDFs) conforming to the file naming convention that would be accepted by myElearning for upload, along with an additional list of 10 students with missing submission files.
The teacher finds the renamed PDF files and missing assignments list in a new folder.

A teacher places only a CSV file in a “filesToRename” folder that is located within a folder named “lib”. The CSV contains data for 50 students and there are 0 PDFs to rename. The teacher runs the program and the system outputs a collection of 0 renamed feedback files (PDFs), along with an additional list of 50 students with missing submission files.The teacher finds the missing assignments list in a new folder.

A teacher places a CSV file and a set of PDF assignment files to be renamed which are placed in a “filesToRename” folder that is located within a folder named “lib”.
The CSV contains data for 50 students and there are 50 PDFs to rename. 50 of these PDFs filenames are valid.
The teacher runs the program and the system outputs a collection of 50 renamed feedback files (PDFs), along with an additional list of 0 students with missing submission files.
The teacher finds the renamed PDF files and missing assignments list in a new folder.

A teacher places a CSV file and a set of PDF assignment files to be renamed which are placed in a “filesToRename” folder that is located within a folder named “lib”.
The CSV contains data for 50 students and there are 50 PDFs to rename. 40 of these PDFs filenames are valid.
The teacher runs the program and the system outputs a collection of 40 renamed feedback files (PDFs), along with 10 problem submissions flagged for review, and an additional list of 0 students with missing submission files.
The teacher finds the renamed PDF files and missing assignments list in a new folder.

A teacher places a CSV file and a set of PDF assignment files to be renamed which are placed in a “filesToRename” folder that is located within a folder named “lib”.
The CSV contains data for 50 students and there are 50 PDFs to rename. 50 of these PDFs filenames are invalid.
The teacher runs the program and the system outputs a collection of 0 renamed feedback files (PDFs), along with 50 problem submissions flagged for review, and an additional list of 0 students with missing submission files.
The teacher finds the renamed PDF files and missing assignments list in a new folder.


Major System Requirements:

The system should accept a set of PDF assignment files to be renamed which are placed in a “filesToRename” folder that is located within a folder named “lib”.
The system should accept a CSV file containing student information such as name and ID number, which is placed in a “filesToRename” folder that is located within a folder named “lib”.
The system should determine whether each PDF requires no name extraction (or possibly renaming) in a medium scenario, requires extraction of name/ID from consistent file name format in a basic scenario, or requires extraction of name/ID from random file name format in a hard scenario.
For each scenario, the system should match the file to the relative student using the students’ names/IDs gathered from the csv file and the current name of the file.
The PDF files should be renamed to the second naming convention using information from the original PDF filenames and student information extracted from the csv file.
The system should add the respective students to a list of students with missing submission files if a file cannot be matched to a student because the original filename excluded both the student’s ID and name, or if a student listed in the csv file is not matched to any assignment file.
The system should output a collection of renamed feedback files (PDFs) conforming to the file naming convention that would be accepted by myElearning for upload. 
The system should output an additional list of missing submission files.
The system should place the renamed PDF files and missing assignments list into a new folder.

Target students: 
Students who included all their student information, both name and ID, in the filename of their assignment file.
Students who included either their name or ID in the filename of their assignment file.
Students with the varying name formats listed below: 

FN- first name LN-last name

FN LN

FN LN1 LN2

FN LN1-LN2

FN1 FN2 LN

FN1 FN2 LN1 LN2

FN1 FN2 LN1-LN2

FN1 FN2 FN3 LN

FN LN1 LN2 LN3

Students who did not submit an assignment file.

- Design:


Design Patterns:

The Design patterns employed in this solution are iterator and template.

Iterator
The Student data was read from the CSV File and the data was stored in student objects. These Student objects were stored in a Student object collection and accessed using the iterator.  Files were read from the folder and placed in a FileItem class for use. These files were stored in file collection and accessed using the iterator. 
The Iterator design pattern supports variations for traversing collections by allowing traversal without exposing the underlying representation of the collections. This pattern reduces repetitive code and improves code readability. Additionally, code is more maintainable, and the system is more reusable and flexible since the interface to the collection is simplified. This design pattern also follows the Open/Closed Principle, allowing new collections and iterators to be implemented without any aspect breaking.

Iterator Design Pattern Code Snippets
Aggregate Interface


Concrete Student Aggregate


Concrete File Aggregate


Iterator Interface


Concrete Student Iterator


Concrete File Iterator


Template
This solution is designed to locate and rename PDFs with 3 naming formats such as basic , medium and hard. These files are processed differently, as a result the template design pattern is used.
The abstract class (parent class) was named PDFFileTemplate and the concrete classes (subclasses),PDFFileBasic, PDFFileMedium, and PDFFileHard implemented all the operations defined as abstract and inherited all other operations within the parent class. The abstract class defined operations necessary to process file names and rename said files according to a specific format. The operation details were implemented by the child classes, where each subclass handled a different file naming format to be processed, renamed and reformatted.
The Template design pattern reduces code duplication and supports code reuse since inheritance is applied. Additionally, the system is more flexible, allowing subclasses to vary/refine/redefine implementations in algorithms. Overall, the readability of code also improves.

Template Design Pattern Code Snippet:
Template Abstract Class



Conformance to SOLID Principles:
Single-Responsibility Principle: classes each have their respective singular responsibility, with all classes being cohesive in their behavior. Additionally, the implementation of the Iterator design pattern also applies this principle into the structure of the code.

Open-Closed Principle: The implementation of the Template and Iterator design patterns models software entities that are open for extension but closed for modification since you can add new types of collections/iterators without breaking the code. 

Liskov Substitution Principle: This principle was not violated when utilizing the Template design pattern since all methods in the parent class were implemented in its subclasses. All objects of the subclasses behave the same way as the objects of the parent class.

Interface Segregation Principle: The use of the Iterator pattern is in accordance with this principle. The interfaces used are simple, are not overly large, and no entities are forced to depend on methods that they do not use.


Class Diagram:
![](file:///C:/Users/zionh/Downloads/OOP%20Class%20Diagram.drawio%20(2).png)

- Implementation: 


How to run:

The project must be opened in an IDE that can run java maven projects. To start the renaming process providing the setup requirements were met , the FileFixer class needs to be ran..

Setup Requirements:
This solution requires a collection of one or more PDF files for renaming, along with a CSV file containing student data. The PDF files and CSV file must be placed in the “filesToRename” folder that is located within the folder name “lib”. 


- Testing and Evaluation: 

Test Cases and Suites:

NumCheckerTest
The NumChecker class is used to determine if a string consists of only numeric values. NumCheckerTest was used to ensure that the class performed accurately.

StudentTest
The student class is responsible for holding student data from the csv file. StudentTest was used to ensure values returned from student objects were accurate.



Demo video link:

https://drive.google.com/folderview?id=1HKo8VGu14hCtdFOJ_ZHXXU7fczPgzCYD