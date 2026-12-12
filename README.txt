Courier Sorting Hub
CS212 - Data Structures, Project 39 (CRN 7235)
Misr University for Science and Technology - Information Technology


About the project
-----------------
This is our C++ console program for a courier sorting center. We register
parcels as they arrive, they wait in line, and then we sort each one into
the bin of its city. We can also search for a parcel, update it, delete
it, or undo the last scan.

We wrote all the data structures ourselves (no STL containers), using
structs and functions without classes.

  Stack (array)    - last 10 scans, used for undo
  Queue            - parcels waiting to be sorted
  Linked list      - destination bins
  BST              - parcels, by tracking code
  Insertion sort   - show parcels by weight


Project structure
-----------------
Courier_Sorting_Hub/
|-- main_procedural.cpp
|-- Courier_Sorting_Hub_-_Project_Report_cs212.docx
|-- README.txt

The code is all in main_procedural.cpp, in this order:

  1. Record types (Parcel, ScanRecord, QNode, Bin, TNode)
  2. Stack
  3. Queue
  4. Linked list (bins)
  5. Binary search tree (parcels) and cleanup
  6. Insertion sort
  7. Input helpers
  8. Program operations (add, sort, undo, search, ...)
  9. main() and the menu


How to compile and run
----------------------
First, if the file is named main_procedural_cpp.txt, rename it to
main_procedural.cpp

Using Visual Studio 2022:
  1. Create a new C++ Console App.
  2. Delete the default .cpp file it creates.
  3. Right click Source Files > Add > Existing Item, and choose
     main_procedural.cpp
  4. Press Ctrl + F5.

Using g++ (open a terminal in the project folder):
  g++ -Wall -Wextra main_procedural.cpp -o courier

Then run it:
  Windows:      courier.exe   (in PowerShell: .\courier.exe)
  Linux/macOS:  ./courier


Project scope
-------------
What the program does:
  - Add, remove and display bins, each with a capacity
  - Register parcels (code, sender, bin, weight)
  - Sort parcels one at a time or all at once
  - Keep the last 10 scans and undo the latest one
  - Search, update and delete waiting parcels
  - Display parcels (inorder, preorder, or by weight)
  - Show the hub status and load sample data
  - A text menu with options 1 to 16, and 0 to exit

What it does not do:
  - No graphical interface
  - No saving to files or databases
  - No multiple users, network, barcode hardware or real routes
  - No dispatching of parcels out of bins


Testing notes
-------------
We ran 26 test cases, and all of them passed. The full table is in the
report. Choose option 16 to load the sample data (3 bins, 6 parcels),
then try these:

  - Option 5 three times: P105, P101, P108 are sorted in order.
  - Reload the program, load the data, choose 6: Giza gets full and
    P107 goes back to the queue.
  - Option 7: undoes the last scan and returns that parcel to the
    back of the queue.
  - Option 10, type p105: finds P105 (small letters work too).
  - Type letters where a number is needed: the program asks again.


Notes
-----
  - Load the sample data only once per run, otherwise the bins are
    added twice.
  - City, sender and tracking code must be one word.
  - Bin ID is from 1 to 999, capacity from 1 to 100.
  - Only waiting parcels can be updated or deleted. For a sorted one,
    undo its scan first (only the latest scan can be undone).
  - A full bin stays full unless recent scans are undone.
  - All data is lost when the program closes.
  - The tree is not balanced, so it gets slower if codes are entered
    in sorted order.


Team
----
  Ahmed Abdelaziz Mohamed (200050030) - sorting, input, menu, testing, report
  Omar Mahmoud El-Nagar   (200067722) - linked list (bins)
  Ahmed Mahmoud Gadalla   (200059723) - binary search tree
  Reham Mohamed Hany      (200075861) - stack and undo
  Malak Mahmoud Sabir     (200067894) - queue and sorting workflow
