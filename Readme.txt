========================================================================
SCSR2043 PROJECT: FREE SPACE MANAGEMENT SIMULATION (Ride-Hailing Case)
========================================================================

1. PROJECT OVERVIEW
-------------------
This project simulates an Operating System's Free Space Management using 
two algorithms: Bitmap and Linked List. The simulation is applied to a 
"Ride-Hailing Platform" case study to demonstrate how the OS handles 
disk fragmentation caused by frequent "Trip Receipt" deletions.

2. SYSTEM REQUIREMENTS
----------------------
* Language: C++11 or higher
* Compiler: G++ (MinGW, GCC, or Clang)
* Source File: main.cpp (Contains all modules merged into one)

3. HOW TO COMPILE & RUN
-----------------------
Step 1: Save the source code as 'main.cpp'.
Step 2: Open your terminal or command prompt.
Step 3: Compile the program using the following command:

    g++ main.cpp -o fsm_simulation

Step 4: Run the executable:

    ./fsm_simulation

4. HOW TO USE THE SIMULATION
----------------------------
Upon running, you will see a menu with three options. Enter the number 
corresponding to the module you want to test:

[1] Bitmap Allocation (Member 1)
    - Visualizes the disk as a series of bits (0/1).
    - Shows sequential scanning for First-Fit allocation.

[2] Linked List Allocation (Member 2)
    - Visualizes the "Free List" ranges (e.g., [Start: 20, Size: 2]).
    - Demonstrates the system skipping small holes.

[3] Comparative Analysis (Member 4)
    - Runs both simulations silently in the background.
    - Outputs a "Performance Analysis" report comparing:
        * Search Efficiency (Total Steps)
        * Memory Overhead (Bytes vs Bits)
        * Fragmentation Handling

5. EXPECTED RESULTS (THE "GOLDEN SCENARIO")
-------------------------------------------
The simulation follows a fixed 8-step scenario designed by the System Architect:

1. System_Firmware (20 blocks) -> Allocates at Block 0.
2. Two "Holes" Created -> Deleting receipts creates gaps at Block 20 and Block 37.
3. Fragmentation Test -> The request 'New_Trip_Data' (3 blocks) will SKIP 
   the holes at 20 and 37 (too small) and allocate at Block 89.

6. GROUP CONTRIBUTIONS

Member 1: Bitmap Module implementation and testing. #ABDELRAHMAN HASSAN ELHODA A24MJ0001

Member 2: Linked List Module implementation and first-fit logic. #JULKAR NAHIN A24MJ4003

Member 3 (Leader/Architect): System architecture, data structure standardization, and case study design. #YIBRIW BINSAMA-AE A24MJ4010

Member 4: Performance analysis, metrics calculation, and results discussion. # MD ARSHAD ALI BHUIYAN A22MJ9007