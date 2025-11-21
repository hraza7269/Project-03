 Project-03
 Library Management System
 Project Overview
This project implements advanced object-oriented programming principles in Python, such as inheritance, polymorphism, abstract base classes, and composition to model a library system where item types, like Books, Journals, and DVDs with specific loan periods, maintain a library.
Features
Abstraction base class LibraryItem for method implementation
Derived class Book, Journal, and DVD for overriding the loan_period method
Run-time polymorphism for invoking multiple types of loan_period methods
Extra Feature
Composition through the Catalog class for maintaining multiple library items
 Technologies
Python 3.x
abc module for abstract base class
 Setup and Usage
1. Clone this repository.
2. Execute the main script:
python main.py
3. The output shows the different loan periods based on item types.
 Design Choices
1. Inheritance for shared behavior.
2. Polymorphism for the ability to treat object-type-related classes uniformly.
3. Composition for the flexibility to manage a collection of items.
 Contributing
Feel free to fork and submit Pull Requests.
 License
MIT
