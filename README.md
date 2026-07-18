# Problem Solving and Python Programming  Exam-Ready Question Bank Solutions

> Prepared strictly from the prescribed textbook *Problem Solving and Python Programming* (E. Balagurusamy) and the accompanying Question Bank. Answers are written in formal, university-exam style, organized unit-wise in the exact order of the question bank.

---

# UNIT 1: Introduction to Computing and Algorithmic Problem Solving

## Question 1
**Question:** Explain the components of Digital computer with a neat diagram.

**Answer:**

### Definition
A digital computer is an electronic device that accepts data as input, processes it according to a set of stored instructions, and produces the desired output. It operates internally on binary digits (0s and 1s).

### Diagram (described)
```
        ┌───────────────────────────────────────────┐
        │              Central Processing Unit        │
 Input  │   ┌───────────┐   ┌───────────┐            │   Output
Devices │──▶│    ALU    │──▶│Control Unit│           │──▶Devices
        │   └───────────┘   └───────────┘            │
        │          ▲               │                  │
        │          │               ▼                  │
        │      Registers      Main Memory              │
        └───────────────────────────────────────────┘
                       ▲          ▲
                       │          │
                 Secondary    System Bus
                  Memory
```

### Components

1. **Input Devices** – Devices such as keyboard, mouse, scanner and touchpad through which data and instructions are supplied to the computer.
2. **Output Devices** – Devices such as monitor, printer and speakers through which the processed result is presented to the user.
3. **Central Processing Unit (CPU)** – The "brain" of the computer; it fetches, decodes and executes instructions. It consists of:
   - **Arithmetic Logic Unit (ALU):** Performs arithmetic operations (addition, subtraction, etc.) and logical operations (comparisons).
   - **Registers:** Small, high-speed storage locations inside the CPU that hold data and addresses temporarily during execution.
   - **Control Unit (CU):** Directs and coordinates the operations of the CPU, memory and I/O devices by generating control signals.
4. **External (Memory) Storage** –
   - **Primary Memory:** Main memory (RAM), volatile in nature; holds the program and data currently in use.
   - **Secondary Memory:** Non-volatile storage such as hard disk, DVD; retains data permanently.
5. **Bus** – A set of communication lines (data bus, address bus, control bus) that connects the CPU, memory and I/O devices and carries data between them, one bit per line.

### Conclusion
Every digital computer, irrespective of its size or generation, is built around these five components. Their coordinated working under the control unit enables the sequential fetch–decode–execute cycle that allows a computer to run programs.

---

## Question 2
**Question:** Write a note on: (i) System Software (ii) Application Software (iii) Input devices (iv) Output devices.

**Answer:**

### (i) System Software
System software provides an interface between the user and the computer hardware and manages system resources so that hardware components (RAM, disk, CD drive, etc.) function properly. It is further classified into:
- **Operating System** – manages files, folders and hardware, and provides ease of access to the user (e.g., Windows, Linux).
- **System Support Software** – utilities that support the OS, such as disk formatting and data-encryption tools.
- **System Development Software** – language translators (compiler, assembler, interpreter) that convert program code into machine language.

### (ii) Application Software
Application software runs on top of system software and helps the user perform specific tasks or solve real-world problems. It is classified as:
- **General-Purpose Software** – usable for more than one type of task, e.g., a word processor.
- **Application-Specific Software** – built for one specific purpose, e.g., an accounting ledger program.
Examples: MS Word, VLC Media Player, Adobe Reader.

### (iii) Input Devices
Input devices supply data and instructions to the computer from the external environment. Examples: keyboard, mouse, scanner, touchpad, joystick, microphone. They convert human-readable data into a machine-understandable (electrical signal) form.

### (iv) Output Devices
Output devices convey the processed information from the computer to the user. Examples: monitor, printer, speaker, plotter. They convert machine-processed data back into a human-readable/perceivable form.

### Conclusion
Hardware alone cannot function meaningfully without software, and software cannot execute without input and output channels; together, system software, application software, and input/output devices form the operational backbone of a computer system.

---

## Question 3
**Question:** Identify the different primary and secondary storages of Computer. Explain each in detail.

**Answer:**

### Definition
Storage refers to the memory that retains a computer's programs and data. It is broadly classified into **primary (temporary) storage** and **secondary (permanent) storage**.

### Primary Storage
Primary storage, also called main or temporary memory, is directly accessible to the CPU and loses its contents when power is switched off (volatile), except for ROM.
1. **RAM (Random Access Memory):** Stores data and programs currently being executed by the CPU; volatile; also called working memory.
2. **ROM (Read Only Memory):** Stores a part of the operating system and instructions executed at start-up; the CPU can only read from it; non-volatile.
3. **Cache Memory:** A very small, extremely fast memory that stores recently/frequently used data; the processor checks the cache before RAM, thereby speeding up processing.

### Secondary Storage
Secondary storage is non-volatile, low-speed, permanent storage that is not directly accessed by the CPU but is used for long-term retention of data.
1. **Hard Disk (HDD):** Provides large-capacity, relatively fast storage on electromagnetically charged surfaces.
2. **Floppy Disk:** An old, low-capacity (max 1.44 MB) portable magnetic storage medium.
3. **Flash Drive (Pen Drive):** A small, portable USB-based storage device.
4. **Memory Card:** A compact, portable storage medium used in cameras, phones, etc.
5. **Compact Disc (CD):** An optical storage medium, faster than floppy disks but slower than hard disks.

### Comparison Table

| Aspect | Primary Storage | Secondary Storage |
|---|---|---|
| Volatility | Volatile (except ROM) | Non-volatile |
| Access by CPU | Direct | Indirect |
| Speed | High | Comparatively low |
| Cost per byte | High | Low |
| Examples | RAM, ROM, Cache | Hard disk, DVD, Flash drive |

### Conclusion
Primary storage provides the CPU with fast, temporary access to active data, while secondary storage provides economical, permanent storage of bulk data. A well-designed computer system uses a hierarchy of both to balance speed and capacity.

---

## Question 4
**Question:** Explain Von Neumann architecture in detail.

**Answer:**

### Definition
The Von Neumann architecture, proposed by John Von Neumann, is also known as the **"stored-program" architecture** because both the program instructions and the data they operate on are stored in the *same* memory unit.

### Structure
The basic structure of the Von Neumann architecture consists of three main components:
1. **Memory:** A single Random Access Memory (RAM) that holds both instructions and data.
2. **Processing Unit** consisting of:
   - **Arithmetic Logic Unit (ALU):** performs arithmetic and logical calculations.
   - **Control Unit (CU):** manages the fetch–decode–execute sequence of the program.
3. **Input/Output System:** Provides the mechanism to accept input and deliver output; results may also be stored on secondary media (CD, floppy, etc.).

### Working Principle
1. Programs and data are stored in the same main memory.
2. Processing of instructions is strictly **sequential** — one instruction is fetched, decoded and executed before the next one is fetched.
3. This repeated cycle is called the **fetch–decode–execute cycle**, also known as the **Von Neumann execution cycle**.

### Characteristics
- Single memory for instructions and data (as opposed to separate instruction/data memories used in Harvard architecture).
- Instructions are executed one at a time, in the order they are fetched (unless a branch/jump occurs).
- Simplifies computer design, since one memory and one bus system serve both instructions and data.

### Conclusion
The Von Neumann architecture forms the theoretical foundation of virtually all modern general-purpose computers. Its stored-program concept — treating instructions as data that can be loaded, modified and executed — is what allows a computer to run any software without being physically rewired.

---

## Question 5
**Question:** Describe the categories of programming languages.

**Answer:**

### Definition
A programming language is a coding language used by programmers to write instructions that a computer can understand and execute. Programming languages are broadly categorized into three types:

### 1. Machine Language
- Lowest-level language consisting purely of 0s and 1s (binary code).
- Directly understood by the computer hardware without any translation.
- Highly machine-dependent and difficult for humans to read or write.

### 2. Assembly Language
- A low-level, symbolic language that uses mnemonics (e.g., ADD, SUB, MUL) instead of raw binary codes.
- Closely resembles machine language and is machine-dependent.
- Requires a translator called an **assembler** to convert it into machine language.

### 3. High-Level Language
- English-like, user-friendly languages (e.g., Python, C, Java) that let the programmer focus on the problem rather than machine details.
- Machine-independent (portable across different computer architectures).
- Requires a **compiler** or **interpreter** to convert the source code into machine language.
- The first high-level language was FORTRAN, followed by COBOL.

### Diagrammatic Classification
```
                Programming Languages
                       │
        ┌──────────────┴──────────────┐
   Low-Level Languages          High-Level Languages
        │
   ┌────┴────┐
Machine   Assembly
Language  Language
```

### Conclusion
As we move from machine language to high-level language, the code becomes easier for humans to write and understand but requires progressively more translation effort by the system before execution. This trade-off between machine efficiency and programmer convenience underlies the design of every programming language category.

---

## Question 6
**Question:** What is an Operating System? Describe the main functions of Operating system.

**Answer:**

### Definition
An **Operating System (OS)** is system software that acts as an interface between the computer hardware and the user. It manages hardware resources and provides a controlled environment in which application programs can run.

### Main Functions
1. **Efficient Hardware Management:** Ensures efficient working of the computer system and coordinates the various hardware components.
2. **Basic I/O Handling:** Performs basic tasks such as accepting input from the keyboard, displaying output on the screen, and managing files/operations on disk drives and peripherals like the mouse and printer.
3. **Multitasking:** Enables two or more programs to run simultaneously on a single system.
4. **Multithreading:** Allows two or more parts (threads) of a single program to run concurrently.
5. **User Interaction:** Allows users to interact with the system through commands (Command Line Interface) or icons/menus (Graphical User Interface).
6. **File and Database Management:** Controls access to files and databases and provides an interface to communication protocols such as TCP/IP.

### Examples
Windows XP/7/8, Linux, Ubuntu, UNIX, Macintosh OS.

### Conclusion
Without an operating system, a computer is reduced to "a blank box," since no hardware component (CPU, memory, I/O devices) can function meaningfully in isolation. The OS is therefore the essential software layer that makes a computer usable.

---

## Question 7
**Question:** Explain Memory Hierarchy with neat diagram.

**Answer:**

### Definition
Memory hierarchy refers to the arrangement of the various types of storage in a computer system in order of their speed, cost and proximity to the CPU. Each level is distinguished by its response (access) time.

### Diagram (described, from fastest/smallest at top to slowest/largest at bottom)
```
              Registers        ▲ Fastest, smallest, most expensive
                 │
              Cache Memory     │
                 │
             Main Memory (RAM) │
                 │
         Disk / Virtual Memory │
                 │
     Magnetic Tape, Remote     ▼ Slowest, largest, cheapest
        Storage, etc.
```

### Explanation of Levels
1. **Registers:** Located inside the CPU; extremely fast but very limited in size; hold data currently being processed.
2. **Cache Memory:** A small, high-speed buffer between the CPU and RAM; stores recently/frequently used instructions and data.
3. **Main Memory (RAM):** Stores the currently executing programs and data; faster than secondary storage but volatile.
4. **Disk / Virtual Memory:** Secondary storage used when RAM is insufficient; slower but has much larger capacity.
5. **Magnetic Tape / Remote Storage:** Used for archival and backup; largest capacity but the slowest access time.

### Key Principle
As we move down the hierarchy: **speed decreases, capacity increases, and cost per byte decreases.** The CPU always tries to find data at the fastest available level first (registers, then cache) before going to slower levels.

### Conclusion
Memory hierarchy is designed to give the illusion of a memory system that is both large in capacity and fast in speed, by keeping frequently used data in the fastest levels and less frequently used data in slower, cheaper levels.

---

## Question 8
**Question:** Explain the methodology of problem solving.

**Answer:**

### Definition
Problem solving methodology refers to the systematic process followed to arrive at a solution once a problem has been thoroughly understood and analysed. A problem itself is defined as a gap between the actual and the desired condition.

### Steps in Problem-Solving Methodology
1. **Problem Analysis:** The problem must first be analysed on the basis of key dimensions:
   - Whether it is **decomposable** into sub-problems or not.
   - Whether solution steps can be **ignored, recovered, or are irrecoverable**.
   - Whether the outcome is **predictable or unpredictable**.
   - Whether the goal is an **absolute or a relative (optimum)** solution.
2. **Development of a Structure Chart:** A structure chart is a hierarchical diagram that shows the logical/functional breakdown of the overall program into smaller modules.
3. **Development of Pseudocode:** Pseudocode is an English-like, informal representation of the algorithm's logic, used to design individual modules identified in the structure chart.
4. **Development of a Flow Chart:** A flow chart is the graphical representation of the same logic using standard symbols, again used to design individual modules.

### Illustration
For "finding the sum of two numbers":
- Pseudocode: `Read a, b → Sum = a + b → Display "the sum is" Sum → End`

### Conclusion
Effective problem solving therefore proceeds from a careful understanding of the problem, through structural decomposition (structure chart), to precise logical design (pseudocode/flow chart), before any actual coding is attempted. Skipping the analysis stage is the most common cause of a poorly designed program.

---

## Question 9
**Question:** Design an algorithm and flowchart to find the greatest among three numbers.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Read three numbers A, B, C
Step 3: If A > B then
            If A > C then
                Display A is the greatest
            Else
                Display C is the greatest
        Else
            If B > C then
                Display B is the greatest
            Else
                Display C is the greatest
Step 4: Stop
```

### Flowchart (described)
```
        Start
          │
    Read A, B, C
          │
      A > B? ──No──┐
       │Yes         │
    A > C?       B > C?
   Yes│  │No    Yes│  │No
 Print A  Print C  Print B  Print C
          │            │
          └─────┬──────┘
              Stop
```

### Python Implementation (for reference / verification)
```python
# Program to find the greatest among three numbers
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))
c = float(input("Enter third number: "))

if a > b:
    if a > c:
        print("The greatest number is", a)
    else:
        print("The greatest number is", c)
else:
    if b > c:
        print("The greatest number is", b)
    else:
        print("The greatest number is", c)
```

### Explanation
The algorithm compares the three numbers pairwise using nested decision structures. First `A` is compared with `B`; whichever is larger is then compared with `C` to identify the overall greatest value. This avoids redundant comparisons and ensures the correct result is printed regardless of the input order.

---

## Question 10
**Question:** Write algorithms and flowcharts to swap the contents of two variables (i) with temporary variable (ii) without using a temporary variable.

**Answer:**

### (i) Swapping With a Temporary Variable

**Algorithm**
```
Step 1: Start
Step 2: Read A, B
Step 3: temp = A
Step 4: A = B
Step 5: B = temp
Step 6: Display A, B
Step 7: Stop
```

**Flowchart (described)**
```
Start → Read A, B → temp = A → A = B → B = temp → Print A, B → Stop
```

**Python Code**
```python
# Swapping using a temporary variable
a = int(input("Enter A: "))
b = int(input("Enter B: "))

temp = a      # store value of a temporarily
a = b         # copy b into a
b = temp      # copy stored original a into b

print("After swapping: A =", a, "B =", b)
```

### (ii) Swapping Without a Temporary Variable

**Algorithm**
```
Step 1: Start
Step 2: Read A, B
Step 3: A = A + B
Step 4: B = A - B
Step 5: A = A - B
Step 6: Display A, B
Step 7: Stop
```

**Flowchart (described)**
```
Start → Read A, B → A = A+B → B = A-B → A = A-B → Print A, B → Stop
```

**Python Code**
```python
# Swapping without a temporary variable (arithmetic method)
a = int(input("Enter A: "))
b = int(input("Enter B: "))

a = a + b
b = a - b
a = a - b

print("After swapping: A =", a, "B =", b)

# Pythonic alternative using tuple assignment (no temp variable needed)
a, b = b, a
```

### Explanation
In the temporary-variable method, the original value of `A` is preserved in `temp` before it is overwritten, allowing safe exchange of values. In the arithmetic method, the sum of the two numbers temporarily encodes both original values, letting each variable be reconstructed from the combined sum without any extra storage. Python additionally provides an elegant built-in mechanism — tuple assignment (`a, b = b, a`) — which performs the swap internally without an explicit temporary variable.

---

## Question 11
**Question:** Develop an algorithm and flowchart to find the area of a triangle given three sides.

**Answer:**

### Formula (Heron's Formula)
For a triangle with sides `a`, `b`, `c`:
```
s = (a + b + c) / 2
Area = sqrt( s * (s-a) * (s-b) * (s-c) )
```

### Algorithm
```
Step 1: Start
Step 2: Read a, b, c
Step 3: s = (a + b + c) / 2
Step 4: Area = sqrt(s * (s-a) * (s-b) * (s-c))
Step 5: Display Area
Step 6: Stop
```

### Flowchart (described)
Start -> Read a,b,c -> Compute s=(a+b+c)/2 -> Compute Area=sqrt(s(s-a)(s-b)(s-c)) -> Print Area -> Stop

### Python Code
```python
import math

# Program to find area of a triangle given three sides
a = float(input("Enter side a: "))
b = float(input("Enter side b: "))
c = float(input("Enter side c: "))

s = (a + b + c) / 2          # semi-perimeter
area = math.sqrt(s * (s - a) * (s - b) * (s - c))   # Heron's formula

print("Area of the triangle is", area)
```

### Explanation
The semi-perimeter `s` is first calculated by halving the sum of all three sides. Heron's formula then computes the area purely from the three side lengths, without requiring the height of the triangle. The `math.sqrt()` function from Python's math module is used to evaluate the square root.

---

## Question 12
**Question:** Design an algorithm and flowchart to check whether a given number is positive, negative or zero.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Read number N
Step 3: If N > 0 then Display "Positive"
Step 4: Else if N < 0 then Display "Negative"
Step 5: Else Display "Zero"
Step 6: Stop
```

### Flowchart (described)
Start -> Read N -> Is N>0? --Yes--> Print "Positive" -> Stop
                    |No
                Is N<0? --Yes--> Print "Negative" -> Stop
                    |No
               Print "Zero" -> Stop

### Python Code
```python
# Program to check whether a number is positive, negative or zero
num = float(input("Enter a number: "))

if num > 0:
    print("The number is Positive")
elif num < 0:
    print("The number is Negative")
else:
    print("The number is Zero")
```

### Explanation
The `if-elif-else` ladder tests conditions in sequence: first whether the number is greater than zero, then whether it is less than zero; if neither holds, the number must be exactly zero. Only one branch executes for any given input.

---

## Question 13
**Question:** Develop an algorithm and flowchart to find area of a circle.

**Answer:**

### Formula
```
Area = pi * r^2
```

### Algorithm
```
Step 1: Start
Step 2: Read radius r
Step 3: Area = 3.14159 * r * r
Step 4: Display Area
Step 5: Stop
```

### Flowchart (described)
Start -> Read r -> Area = pi * r^2 -> Print Area -> Stop

### Python Code
```python
import math

# Program to find the area of a circle
r = float(input("Enter the radius of the circle: "))
area = math.pi * r * r        # math.pi gives an accurate value of pi

print("Area of the circle is", area)
```

### Explanation
The formula for the area of a circle requires only the radius as input. Python's `math` module provides the constant `math.pi`, which is more accurate than manually typing `3.14`, ensuring a precise result.

---

## Question 14
**Question:** Design an algorithm and flowchart to check whether the given number is multiple of 3 or not.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Read number N
Step 3: If N % 3 == 0 then Display "N is a multiple of 3"
Step 4: Else Display "N is not a multiple of 3"
Step 5: Stop
```

### Flowchart (described)
Start -> Read N -> Is N%3==0? --Yes--> Print "Multiple of 3" -> Stop
                    |No
               Print "Not a multiple of 3" -> Stop

### Python Code
```python
# Program to check whether a number is a multiple of 3
num = int(input("Enter a number: "))

if num % 3 == 0:
    print(num, "is a multiple of 3")
else:
    print(num, "is not a multiple of 3")
```

### Explanation
The modulus operator `%` returns the remainder of the division of `num` by 3. If the remainder is zero, the number divides evenly into 3 and is therefore a multiple of 3; otherwise, it is not.

---

## Question 15
**Question:** Develop an algorithm and flowchart to check whether the given year is Leap year or not.

**Answer:**

### Rule
A year is a leap year if it is divisible by 4, but century years (divisible by 100) are leap years only if they are also divisible by 400.

### Algorithm
```
Step 1: Start
Step 2: Read year Y
Step 3: If Y % 4 == 0 then
           If Y % 100 == 0 then
              If Y % 400 == 0 then Display "Leap Year"
              Else Display "Not a Leap Year"
           Else Display "Leap Year"
        Else Display "Not a Leap Year"
Step 4: Stop
```

### Flowchart (described)
Start -> Read Y -> Y%4==0? --No--> Print "Not Leap" -> Stop
           |Yes
       Y%100==0? --No--> Print "Leap Year" -> Stop
           |Yes
       Y%400==0? --Yes--> Print "Leap Year" -> Stop
           |No
      Print "Not Leap" -> Stop

### Python Code
```python
# Program to check whether a given year is a leap year
year = int(input("Enter a year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print(year, "is a Leap Year")
        else:
            print(year, "is not a Leap Year")
    else:
        print(year, "is a Leap Year")
else:
    print(year, "is not a Leap Year")
```

### Explanation
The nested conditions implement the standard Gregorian calendar rule: every 4th year is a leap year, except century years, which must additionally be divisible by 400 to qualify (e.g., 2000 is a leap year, but 1900 is not).

---

## Question 16
**Question:** Differentiate between Algorithms and Flowcharts.

**Answer:**

### Definitions
- **Algorithm:** A finite, ordered sequence of steps written in an English-like (textual) form that describes a process independent of any programming language.
- **Flow Chart:** A graphical/pictorial representation of the same algorithmic logic, drawn using standard symbols (terminal, input/output, process, decision, flow lines, connector) to show the sequence of operations.

### Comparison Table

| Basis | Algorithm | Flow Chart |
|---|---|---|
| Representation | Textual, step-by-step statements | Graphical, using standardized symbols |
| Understandability | Requires reading through steps | Easier to visualize at a glance |
| Preparation Time | Relatively faster to write | Takes longer to draw, especially for complex logic |
| Modification | Easy to modify | Difficult to modify once drawn |
| Detail Level | Can express complex logic more compactly | Becomes unwieldy for very complex programs |
| Use | Preferred for a rough design / documentation | Preferred to visually explain the flow of control |

### Conclusion
Both are tools used at the problem-solving/design stage before actual coding: an algorithm expresses the logic in words, whereas a flowchart expresses the same logic pictorially. Programmers often use both together to design a solution before coding it.

---

## Question 17
**Question:** Identify the differences between Hardware and Software.

**Answer:**

### Definitions
- **Hardware:** The physical, tangible components of a computer system that can be seen and touched, such as the CPU, RAM, keyboard, monitor and hard disk.
- **Software:** A collection of programs and instructions that tell the hardware what to do and how to do it; it cannot be touched physically.

### Comparison Table

| Basis | Hardware | Software |
|---|---|---|
| Nature | Physical/tangible | Logical/intangible |
| Manufacturing | Manufactured in a factory | Developed/coded by programmers |
| Wear and Tear | Deteriorates with physical usage over time | Does not wear out, but may become outdated |
| Dependency | Cannot function without software instructions | Cannot execute without hardware to run on |
| Examples | CPU, RAM, keyboard, monitor, printer | Operating system, MS Word, compilers |
| Replacement | Replaced physically when damaged | Updated or reinstalled |

### Conclusion
Hardware and software are complementary and interdependent: hardware provides the physical platform for execution, while software provides the instructions that make the hardware perform useful work.

---

## Question 18
**Question:** Design an algorithm and flowchart to print factors of a given number.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Read number N
Step 3: Set i = 1
Step 4: Repeat while i <= N
            If N % i == 0 then Display i (i is a factor)
            i = i + 1
Step 5: Stop
```

### Flowchart (described)
Start -> Read N -> i=1 -> i<=N? --No--> Stop
                    |Yes
              N%i==0? --Yes--> Print i
                    |
                i = i+1  (loop back to i<=N?)

### Python Code
```python
# Program to print all factors of a given number
n = int(input("Enter a number: "))

print("Factors of", n, "are:")
for i in range(1, n + 1):        # check every number from 1 to n
    if n % i == 0:                # i is a factor if it divides n exactly
        print(i)
```

### Explanation
The algorithm iterates through every integer from 1 to `N` and checks, using the modulus operator, whether that integer divides `N` exactly (remainder zero). Every integer satisfying this condition is a factor of `N` and is displayed.

---

## Question 19
**Question:** Develop an algorithm and flowchart to convert temperature from Celsius to Fahrenheit.

**Answer:**

### Formula
```
F = (C * 9/5) + 32
```

### Algorithm
```
Step 1: Start
Step 2: Read temperature in Celsius, C
Step 3: F = (C * 9 / 5) + 32
Step 4: Display F
Step 5: Stop
```

### Flowchart (described)
Start -> Read C -> F = (C*9/5)+32 -> Print F -> Stop

### Python Code
```python
# Program to convert Celsius to Fahrenheit
celsius = float(input("Enter temperature in Celsius: "))
fahrenheit = (celsius * 9 / 5) + 32

print("Temperature in Fahrenheit is", fahrenheit)
```

### Explanation
The linear conversion formula scales the Celsius value by `9/5` and adds an offset of `32` to align the two temperature scales (0 degrees C = 32 degrees F and 100 degrees C = 212 degrees F).

---

## Question 20
**Question:** Write an algorithm and flowchart to compute Simple interest.

**Answer:**

### Formula
```
Simple Interest (SI) = (P * R * T) / 100
```
where `P` = Principal, `R` = Rate of interest per annum, `T` = Time in years.

### Algorithm
```
Step 1: Start
Step 2: Read Principal P, Rate R, Time T
Step 3: SI = (P * R * T) / 100
Step 4: Display SI
Step 5: Stop
```

### Flowchart (described)
Start -> Read P, R, T -> SI = (P*R*T)/100 -> Print SI -> Stop

### Python Code
```python
# Program to compute Simple Interest
p = float(input("Enter Principal amount: "))
r = float(input("Enter Rate of interest: "))
t = float(input("Enter Time period (in years): "))

si = (p * r * t) / 100
print("Simple Interest is", si)
```

### Explanation
The program reads the three required values -- principal, rate and time -- and directly applies the standard simple-interest formula to compute and display the result.

---

# UNIT 2: Introduction to Python and Data, Expressions, Statements

## Question 1
**Question:** Explain Standard data types of python in detail.

**Answer:**

### Definition
A data type indicates the kind of value a variable can hold and the operations that can be performed on it. Python is dynamically typed — the interpreter automatically determines the type of a variable at runtime. Python has six standard (basic) data types.

### 1. Numeric
Represents numbers and is subdivided into integers (whole numbers, no upper bound in Python) and floating-point numbers (numbers with a decimal/fractional part).
```python
num1 = 2      # integer
num2 = 2.5    # float
```

### 2. String
An ordered sequence of characters enclosed in single or double quotes. Strings support slicing, concatenation (`+`) and repetition (`*`).
```python
s = "Hello"
```

### 3. List
An ordered, mutable, indexable sequence of items enclosed in square brackets `[]`; can hold items of different types.
```python
lst = [1, "two", 3.0]
```

### 4. Tuple
Similar to a list but enclosed in parentheses `()` and **immutable** — once created, its elements cannot be changed.
```python
tup = (7, "eight", 9)
```

### 5. Dictionary
An unordered collection of **key : value** pairs enclosed in curly braces `{}`; values are accessed via unique keys rather than numeric indices.
```python
d = {1: "first", "second": 2}
```

### 6. Boolean
Represents one of two values, `True` or `False`; used to store the result of comparisons and logical operations.
```python
flag = True
```

### Additional Type: Set
Python also provides **Set**, an unordered collection of unique (non-duplicate) values, supporting union, intersection, difference and symmetric-difference operations.

### The `type()` Function
The built-in `type()` function returns the data type of any object passed to it, and is commonly used to verify a variable's type.
```python
x = 10
print(type(x))     # <class 'int'>
```

### Conclusion
Python's rich set of built-in data types — numeric, string, list, tuple, dictionary, Boolean (and set) — allows a programmer to model virtually any real-world data structure without needing to declare types explicitly, since Python infers the type automatically from the assigned value.

---

## Question 2
**Question:** Illustrate the following operators in detail: (i) Arithmetic operators (ii) Logical operators.

**Answer:**

### (i) Arithmetic Operators
Arithmetic operators are used to perform mathematical operations such as addition, subtraction, multiplication and division on numeric operands.

| Operator | Description | Example |
|---|---|---|
| `+` | Addition | `10+20 = 30` |
| `-` | Subtraction | `10-20 = -10` |
| `*` | Multiplication | `10*20 = 200` |
| `/` | Division (true division, gives float) | `5/2 = 2.5` |
| `**` | Exponentiation (power) | `5**2 = 25` |
| `%` | Modulus (remainder) | `5%2 = 1` |
| `//` | Floor division (quotient, no fraction) | `5//2 = 2` |

```python
x, y = 10, 3
print(x + y, x - y, x * y, x / y, x ** y, x % y, x // y)
# Output: 13 7 30 3.3333333333333335 1000 1 3
```

### (ii) Logical Operators
Logical operators combine two or more Boolean expressions and always evaluate to `True` or `False`.

| Operator | Description | Example (x=True, y=False) |
|---|---|---|
| `and` | True only if both operands are True | `x and y` → `False` |
| `or` | True if at least one operand is True | `x or y` → `True` |
| `not` | Reverses the Boolean value of the operand | `not x` → `False` |

```python
x = True
y = False
print(x and y)   # False
print(x or y)    # True
print(not x)     # False
```

### Conclusion
Arithmetic operators handle numeric computation, while logical operators handle decision-making by combining conditional expressions — both are fundamental building blocks of any Python expression.

---

## Question 3
**Question:** Illustrate the following operators in detail: (i) Comparison operators (ii) Identity operators.

**Answer:**

### (i) Comparison (Relational) Operators
Comparison operators compare two operands and always return a Boolean result (`True`/`False`).

| Operator | Description | Example (x=10, y=20) |
|---|---|---|
| `==` | Equal to | `10==20` → False |
| `!=` | Not equal to | `10!=20` → True |
| `>` | Greater than | `10>20` → False |
| `<` | Less than | `10<20` → True |
| `>=` | Greater than or equal to | `10>=20` → False |
| `<=` | Less than or equal to | `10<=20` → True |

```python
x, y = 10, 20
print(x == y, x != y, x > y, x < y, x >= y, x <= y)
# Output: False True False True False True
```

### (ii) Identity Operators
Identity operators check whether two variables refer to the **same object in memory**, rather than merely having equal values.

| Operator | Description | Example |
|---|---|---|
| `is` | Returns True if both operands refer to the same object | `x is y` |
| `is not` | Returns True if operands do not refer to the same object | `x is not y` |

```python
x = 12
y = 12
print(x is y)       # True (small integers are cached/same object)

y = 10
print(x is not y)   # True
```

### Conclusion
While comparison operators test equality of *value*, identity operators test equality of *reference* (memory location). This distinction becomes important with mutable objects such as lists, where two variables can hold equal values yet be distinct objects in memory.

---

## Question 4
**Question:** (a) Write a python program to check whether the given triangle is equilateral, isosceles or scalene. (b) Develop a python program to print the sum of squares of n natural numbers.

**Answer:**

### (a) Type of Triangle
```python
# Program to check whether a triangle is equilateral, isosceles or scalene
a = float(input("Enter side a: "))
b = float(input("Enter side b: "))
c = float(input("Enter side c: "))

if a == b == c:
    print("Equilateral Triangle")
elif a == b or b == c or a == c:
    print("Isosceles Triangle")
else:
    print("Scalene Triangle")
```
**Explanation:** The program first checks if all three sides are equal (equilateral). If not, it checks whether any two sides are equal (isosceles). If neither condition holds, all three sides are different, making the triangle scalene.

### (b) Sum of Squares of n Natural Numbers
```python
# Program to print the sum of squares of first n natural numbers
n = int(input("Enter the value of n: "))
sum_sq = 0

for i in range(1, n + 1):
    sum_sq = sum_sq + (i * i)      # add square of i to running total

print("Sum of squares of first", n, "natural numbers is", sum_sq)
```
**Explanation:** A `for` loop iterates from 1 to `n`. In each iteration, the square of the current number is added to the accumulator `sum_sq`, which finally holds `1² + 2² + ... + n²`.

---

## Question 5
**Question:** (a) Design a Python program to check the state of water whether it is ice, in liquid form or in gaseous form based on the temperature. (b) Develop a python program to print the numbers that are multiples of 7 between 1 to 100.

**Answer:**

### (a) State of Water
```python
# Program to check the state of water based on temperature
temp = float(input("Enter the temperature: "))

if temp < 0:
    print("Water is in Ice (solid) form")
elif temp > 100:
    print("Water is in Gaseous form")
else:
    print("Water is in Liquid form")
```
**Explanation:** Water freezes below 0°C and boils above 100°C at standard pressure. The `if-elif-else` structure classifies the given temperature into ice, liquid or gaseous state accordingly.

### (b) Multiples of 7 Between 1 and 100
```python
# Program to print multiples of 7 between 1 and 100
print("Multiples of 7 between 1 and 100:")
for num in range(1, 101):
    if num % 7 == 0:
        print(num)
```
**Explanation:** The `for` loop scans every integer from 1 to 100; the `if` condition tests divisibility by 7 using the modulus operator, and qualifying numbers are printed.

---

## Question 6
**Question:** Develop a python program to print the numbers that are multiples of 7 between 1 to 100.

**Answer:**

```python
# Program to print multiples of 7 between 1 and 100
for num in range(1, 101):
    if num % 7 == 0:      # remainder zero means num is a multiple of 7
        print(num)
```

### Explanation
The program uses `range(1, 101)` to generate numbers from 1 to 100 inclusive. For each number, the modulus operator checks whether the remainder on dividing by 7 is zero; if so, the number is a multiple of 7 and is printed. This demonstrates use of the `for` loop together with the `range()` function and the modulus operator.

---

## Question 7
**Question:** Illustrate the following operators with suitable examples: (i) Membership operators (ii) Bitwise operators.

**Answer:**

### (i) Membership Operators
Membership operators test whether a value is present in a sequence (string, list, tuple, etc.).

| Operator | Description |
|---|---|
| `in` | Returns True if the item is found in the sequence |
| `not in` | Returns True if the item is not found in the sequence |

```python
lst = [21, 13, 10, 17]
print(10 in lst)        # True
print(99 not in lst)    # True
```

### (ii) Bitwise Operators
Bitwise operators operate on the individual bits of integer operands.

| Operator | Description | Example (x=10=1010, y=12=1100) |
|---|---|---|
| `&` | Bitwise AND | `x & y = 8` (1000) |
| `\|` | Bitwise OR | `x \| y = 14` (1110) |
| `^` | Bitwise XOR | `x ^ y = 6` (0110) |
| `~` | Bitwise NOT (inverse) | `~x = -11` |
| `<<` | Left shift | `x << 2 = 40` |
| `>>` | Right shift | `x >> 2 = 2` |

```python
x, y = 10, 12
print(x & y, x | y, x ^ y, ~x, x << 2, x >> 2)
# Output: 8 14 6 -11 40 2
```

### Conclusion
Membership operators are used chiefly to search within collections, while bitwise operators manipulate the underlying binary representation of integers, and are commonly used in low-level programming such as flags, masking and performance-critical numeric operations.

---

## Question 8
**Question:** Solve the following by considering the precedence and associativity of operators. Given a=4, b=10, c=5, d=2, e=3: (i) Y = a+(b-e)*d+c (ii) Z = d+a-e*c-b+c

**Answer:**

### Given Values
`a = 4, b = 10, c = 5, d = 2, e = 3`

### (i) Y = a + (b - e) * d + c
| Step | Operation | Result |
|---|---|---|
| 1 | Parentheses: `(b - e)` = `(10 - 3)` | `7` |
| 2 | Multiplication: `7 * d` = `7 * 2` | `14` |
| 3 | `a + 14` = `4 + 14` | `18` |
| 4 | `18 + c` = `18 + 5` | **`Y = 23`** |

### (ii) Z = d + a - e * c - b + c
By precedence, multiplication (`e * c`) is evaluated first; then addition and subtraction are evaluated left-to-right (equal precedence, left associative).
| Step | Operation | Result |
|---|---|---|
| 1 | `e * c` = `3 * 5` | `15` |
| 2 | `d + a` = `2 + 4` | `6` |
| 3 | `6 - 15` | `-9` |
| 4 | `-9 - b` = `-9 - 10` | `-19` |
| 5 | `-19 + c` = `-19 + 5` | **`Z = -14`** |

### Explanation
Python evaluates expressions according to a fixed precedence order — parentheses first, then exponentiation, then multiplication/division/modulus/floor-division, and finally addition/subtraction. Operators of equal precedence (such as `+` and `-`) are evaluated using **left-to-right associativity**.

---

## Question 9
**Question:** Write a python program to demonstrate bitwise operators.

**Answer:**

```python
# Program to demonstrate bitwise operators
x = 10     # binary: 0000 1010
y = 12     # binary: 0000 1100

print("x & y  =", x & y)     # Bitwise AND  -> 8
print("x | y  =", x | y)     # Bitwise OR   -> 14
print("x ^ y  =", x ^ y)     # Bitwise XOR  -> 6
print("~x     =", ~x)        # Bitwise NOT  -> -11
print("x << 2 =", x << 2)    # Left shift   -> 40
print("x >> 2 =", x >> 2)    # Right shift  -> 2
```

### Explanation
The program applies each bitwise operator to the same pair of operands, `x` and `y`. Internally, Python converts the decimal numbers to their binary form, performs the bit-level operation, and converts the result back to decimal for display — demonstrating AND, OR, XOR, NOT and the two shift operators in a single program.

---

## Question 10
**Question:** Write a python program to find factorial of n.

**Answer:**

```python
# Program to find the factorial of a number
n = int(input("Enter a number: "))
fact = 1

if n < 0:
    print("Factorial does not exist for negative numbers")
elif n == 0:
    print("Factorial of 0 is 1")
else:
    for i in range(1, n + 1):
        fact = fact * i          # multiply the running product by i
    print("Factorial of", n, "is", fact)
```

### Explanation
The variable `fact` is initialized to 1 (the multiplicative identity). The `for` loop multiplies `fact` successively by every integer from 1 to `n`, thereby computing `n! = 1 × 2 × 3 × ... × n`. Special cases (0 and negative numbers) are handled separately since the factorial of 0 is defined as 1 and factorials of negative numbers do not exist.

---

## Question 11
**Question:** Write a python program to convert kilogram to pound (Note: pound = 2.20462 * kg).

**Answer:**

```python
# Program to convert kilograms to pounds
kg = float(input("Enter weight in kilograms: "))
pound = 2.20462 * kg

print(kg, "kg is equal to", pound, "pounds")
```

### Explanation
The program reads the weight in kilograms and multiplies it by the conversion constant `2.20462` (the number of pounds in one kilogram) to obtain the equivalent weight in pounds.

---

## Question 12
**Question:** Develop a python program to generate Fibonacci series.

**Answer:**

```python
# Program to generate the Fibonacci series up to n terms
n = int(input("Enter number of terms: "))
first, second = 0, 1
count = 0

print("Fibonacci Series:")
while count < n:
    print(first, end=" ")
    first, second = second, first + second   # move to next pair of terms
    count += 1
```

### Explanation
The Fibonacci series is defined as `F(n) = F(n-1) + F(n-2)`, with the first two terms being 0 and 1. The program uses two variables, `first` and `second`, to track the last two terms; in each iteration it prints `first`, then simultaneously updates both variables using tuple assignment so that `second` becomes the new `first`, and the sum becomes the new `second`.

---

## Question 13
**Question:** Differentiate between while and for loops in python.

**Answer:**

### Definitions
- **`for` loop:** An iterator-based loop that traverses the elements of any ordered sequence (list, string, tuple, `range()`, etc.) automatically, one item per iteration.
- **`while` loop:** A condition-controlled loop that repeats a block of statements as long as a given Boolean condition remains `True`.

### Comparison Table

| Basis | for loop | while loop |
|---|---|---|
| Control mechanism | Iterates over a sequence/iterable | Iterates based on a condition |
| Use case | Known/fixed number of iterations | Unknown number of iterations, condition-dependent |
| Initialization | Handled implicitly by the iterable | Must be done manually before the loop |
| Update | Automatic (next item of sequence) | Must be done manually inside the loop body |
| Risk of Infinite Loop | Low | Higher, if condition/update is written incorrectly |
| Syntax | `for x in sequence:` | `while condition:` |

### Example
```python
# for loop
for i in range(5):
    print(i)

# equivalent while loop
i = 0
while i < 5:
    print(i)
    i += 1
```

### Conclusion
A `for` loop is preferred when the number of iterations is known in advance (e.g., traversing a list), while a `while` loop is preferred when looping must continue until a certain condition becomes false, and the number of iterations cannot be predetermined.

---

## Question 14
**Question:** Illustrate range() and input() function in python.

**Answer:**

### `range()` Function
`range()` is a built-in function that generates a sequence of numbers following an arithmetic progression; it is most commonly used to control the number of iterations of a `for` loop.

```python
print(list(range(8)))         # [0, 1, 2, 3, 4, 5, 6, 7]
print(list(range(3, 9)))      # [3, 4, 5, 6, 7, 8]
print(list(range(3, 40, 5)))  # [3, 8, 13, 18, 23, 28, 33, 38]
```
- `range(n)` generates numbers from `0` to `n-1`.
- `range(begin, end)` generates numbers from `begin` to `end-1`.
- `range(begin, end, step)` generates numbers from `begin` to `end-1` in steps of `step`.

### `input()` Function
`input()` is a built-in function used to accept data from the keyboard. It displays an optional prompt string, halts program execution until the user types a value and presses Enter, and **always returns the value as a string** (which can then be cast to `int`, `float`, etc., as required).

```python
name = input("What is your name? ")
age = int(input("Enter your age: "))
print("Hello", name, "you are", age, "years old.")
```

### Conclusion
`range()` provides a convenient, memory-efficient way to generate a numeric sequence for iteration, whereas `input()` is the standard mechanism for capturing interactive data from the user during program execution.

---

## Question 15
**Question:** Demonstrate the difference between 'break' and 'continue' statements.

**Answer:**

### Definitions
- **`break`**: Immediately terminates the loop in which it appears; control passes to the statement immediately following the loop.
- **`continue`**: Skips the remaining statements in the current iteration of the loop and moves control back to the beginning of the loop for the next iteration.

### Comparison Table

| Basis | break | continue |
|---|---|---|
| Effect | Exits the loop completely | Skips only the current iteration |
| Loop `else` clause | Skipped if break is executed | Executed normally |
| Typical use | Stop searching once a match is found | Skip unwanted values, continue processing |

### Example
```python
# break example
for i in range(1, 10):
    if i == 5:
        break            # loop terminates completely when i == 5
    print(i)             # prints 1 2 3 4

# continue example
for i in range(1, 10):
    if i % 2 != 0:
        continue         # skips printing for odd numbers
    print(i)              # prints 2 4 6 8
```

### Conclusion
`break` is used when the loop needs to stop entirely on satisfying some condition, whereas `continue` is used when only the current iteration needs to be skipped, while the loop itself should keep running.

---

## Question 16
**Question:** Explain if-elif-else statement with suitable example.

**Answer:**

### Definition
The `if-elif-else` statement is a multi-way decision-making construct that allows a program to test several conditions in sequence and execute the block of code corresponding to the first condition that evaluates to `True`. If none of the conditions are true, the optional `else` block is executed.

### Syntax
```python
if expression1:
    statement1
elif expression2:
    statement2
elif expression3:
    statement3
else:
    statement4
```

### Example
```python
# Program to assign a grade based on marks
marks = int(input("Enter marks: "))

if marks >= 90:
    print("Grade: S")
elif marks >= 80:
    print("Grade: A")
elif marks >= 65:
    print("Grade: B")
elif marks >= 50:
    print("Grade: C")
else:
    print("Grade: F")
```

### Explanation
Python checks the conditions from top to bottom. As soon as one condition is found `True`, its corresponding block executes and the remaining `elif`/`else` blocks are skipped entirely. If none of the `if`/`elif` conditions are satisfied, the final `else` block executes as the default case. There can be any number of `elif` blocks, but at most one `if` and one `else`.

---

## Question 17
**Question:** Write a python program to check whether the given number is prime or not.

**Answer:**

```python
# Program to check whether a number is prime
num = int(input("Enter a number: "))
is_prime = True

if num <= 1:
    is_prime = False
else:
    for i in range(2, int(num ** 0.5) + 1):   # check divisors up to sqrt(num)
        if num % i == 0:
            is_prime = False
            break

if is_prime:
    print(num, "is a Prime number")
else:
    print(num, "is not a Prime number")
```

### Explanation
A number is prime if it is greater than 1 and has no divisors other than 1 and itself. The program checks divisibility only up to the square root of the number (since any factor larger than the square root would have a corresponding factor smaller than it), which makes the check efficient. If any divisor is found, `is_prime` is set to `False` and the loop exits using `break`.

---

## Question 18
**Question:** Develop a python program to check whether a person is eligible for voting or not.

**Answer:**

```python
# Program to check voting eligibility
age = int(input("Enter your age: "))

if age >= 18:
    print("You are eligible to vote")
else:
    print("You are not eligible to vote")
```

### Explanation
As per electoral rules, a person becomes eligible to vote upon reaching 18 years of age. The program compares the entered age with 18 using a simple `if-else` statement and displays the corresponding eligibility message.

---

## Question 19
**Question:** Write a python program to reverse a given four digit integer number and check whether it is a palindrome or not. Output the given number with suitable message. (Using while statement)

**Answer:**

```python
# Program to reverse a 4-digit number and check palindrome using while loop
num = int(input("Enter a four digit number: "))
original = num
reverse = 0

while num > 0:
    digit = num % 10          # extract the last digit
    reverse = reverse * 10 + digit   # append it to the reverse number
    num = num // 10           # remove the last digit

if original == reverse:
    print(original, "is a Palindrome number")
else:
    print(original, "is not a Palindrome number. Its reverse is", reverse)
```

### Explanation
Inside the `while` loop, the last digit of `num` is repeatedly extracted using `% 10` and appended to `reverse` (after shifting it one place using `* 10`), while the last digit is removed from `num` using integer (floor) division `// 10`. The loop continues until `num` becomes 0, at which point `reverse` holds the digit-reversed number. This reversed value is then compared with the original number to determine whether it is a palindrome.

---

## Question 20
**Question:** Write a python program that accepts total number of working days and total number of days absent from the user and calculate the percentage of class attended. If the percentage is less than 75, then the student cannot appear for the exam.

**Answer:**

```python
# Program to calculate attendance percentage and check exam eligibility
working_days = int(input("Enter total number of working days: "))
days_absent = int(input("Enter number of days absent: "))

days_present = working_days - days_absent
percentage = (days_present / working_days) * 100

print("Attendance Percentage: %.2f%%" % percentage)

if percentage < 75:
    print("You are NOT eligible to appear for the exam")
else:
    print("You are eligible to appear for the exam")
```

### Explanation
The number of days present is obtained by subtracting the days absent from the total working days. The attendance percentage is then calculated as `(days present / total working days) * 100`. Finally, an `if-else` statement compares this percentage against the eligibility threshold of 75% and displays the appropriate message.

---

## Question 21
**Question:** Write a python program to accept the cost price of a bike and display the road tax to be paid according to the given criteria (Cost > 100000: 15%; Cost > 50000 and <= 100000: 10%; Cost <= 50000: 5%).

**Answer:**

```python
# Program to calculate road tax based on the cost price of a bike
cost = float(input("Enter the cost price of the bike: "))

if cost > 100000:
    tax_rate = 15
elif cost > 50000:            # implies cost is also <= 100000
    tax_rate = 10
else:                          # cost <= 50000
    tax_rate = 5

tax = (tax_rate / 100) * cost
print("Road tax to be paid: Rs.", tax, "(", tax_rate, "% )")
```

### Explanation
The `if-elif-else` ladder tests the cost price against the given thresholds in descending order. Because Python evaluates conditions sequentially and stops at the first `True` condition, writing `elif cost > 50000` after the first check for `cost > 100000` correctly restricts this branch to the range `50000 < cost <= 100000`, without needing to explicitly write the upper bound.

---

## Question 22
**Question:** Write a python program to accept the percentage from the user and display the grade according to the given criteria.

**Answer:**

```python
# Program to display grade based on percentage
percentage = float(input("Enter the percentage: "))

if percentage > 90:
    grade = "S"
elif percentage > 80:
    grade = "A"
elif percentage >= 65:
    grade = "B"
elif percentage >= 50:
    grade = "C"
else:
    grade = "F"

print("Grade:", grade)
```

### Explanation
The program compares the entered percentage against each threshold, from the highest boundary downwards, using an `if-elif-else` ladder. As soon as a matching range is found, the corresponding grade is assigned and all subsequent conditions are skipped, ensuring that each percentage value maps to exactly one grade.

---

# UNIT 3: Functions

## Question 1
**Question:** Define a function. With an example for each, explain the different types of functions.

**Answer:**

### Definition
A **function** is a self-contained block of organized, reusable code that performs a specific task. Once defined, a function can be invoked (called) any number of times without rewriting its logic, thereby reducing code duplication and improving clarity.

### Types of Functions
Python functions are broadly classified into two types:

**1. Built-in Functions**
Functions that are already defined within the Python language and can be used directly without any prior definition, e.g., `len()`, `abs()`, `dir()`, `type()`.
```python
print(len("Python"))     # Output: 6
print(abs(-25))          # Output: 25
```

**2. User-Defined Functions**
Functions that are created by the programmer using the `def` keyword to perform a specific, custom task.
```python
def greet(name):
    print("Hello,", name)

greet("John")             # Output: Hello, John
```

User-defined functions can be further categorized based on parameters/return value:
- **Function with no arguments and no return value**
- **Function with arguments but no return value**
- **Function with arguments and a return value**
- **Anonymous (lambda) functions** — single-expression functions defined without `def`.

```python
def add(a, b):            # arguments + return value
    return a + b

square = lambda x: x * x  # anonymous function
```

### Advantages of Using Functions
- Reduce duplication of code.
- Break large, complex problems into smaller, manageable parts.
- Improve code readability and maintainability.
- Allow code reuse across a program.

### Conclusion
Functions — whether built-in or user-defined — are the fundamental unit of modular programming in Python, allowing a task to be defined once and executed repeatedly with different inputs.

---

## Question 2
**Question:** Explain the following with any python program example: (a) Type coercion (b) Type conversion.

**Answer:**

### (a) Type Coercion (Implicit Conversion)
Type coercion is the **automatic**, implicit conversion of one data type into another performed by the Python interpreter itself, without any explicit instruction from the programmer — typically when an expression mixes an `int` and a `float`.

```python
# Type coercion example
minutes = 59
result = minutes / 60.0     # denominator is float
print(result)                # 0.9833333333333333
print(type(result))          # <class 'float'>
```
Here, since one operand (`60.0`) is already a float, Python automatically converts `minutes` to a float before performing the division — the programmer did not explicitly convert it.

### (b) Type Conversion (Explicit Conversion)
Type conversion is the **manual**, explicit conversion of one data type to another performed by the programmer using built-in conversion functions such as `int()`, `float()`, `str()`.

```python
# Type conversion example
a = 5.9
b = int(a)          # explicit float-to-int conversion
print(b)             # 5

c = "25"
d = int(c) + 10      # explicit string-to-int conversion
print(d)              # 35

e = str(100) + " runs"   # explicit int-to-string conversion
print(e)                  # 100 runs
```

### Comparison Table

| Basis | Type Coercion | Type Conversion |
|---|---|---|
| Performed by | Python interpreter automatically | Programmer explicitly |
| Trigger | Mixed-type expressions | Explicit function call (`int()`, `float()`, `str()`) |
| Also known as | Implicit conversion | Explicit conversion |

### Conclusion
Type coercion happens silently to make an expression evaluable, whereas type conversion is a deliberate action taken by the programmer to reinterpret data in the required type.

---

## Question 3
**Question:** Discuss any 5 mathematical functions with an example.

**Answer:**

### Introduction
Python provides a built-in `math` module containing numerous mathematical functions. Before use, the module must be imported using `import math`.

### 1. `math.sqrt(x)` — Square Root
Returns the non-negative square root of `x`.
```python
import math
print(math.sqrt(25))    # 5.0
```

### 2. `math.pow(x, y)` — Power
Returns `x` raised to the power `y` (as a float).
```python
print(math.pow(2, 3))   # 8.0
```

### 3. `math.log(x[, base])` — Logarithm
Returns the natural logarithm of `x` (base *e*) by default, or logarithm to the given base if specified.
```python
print(math.log(10))         # 2.302585092994046 (base e)
print(math.log10(18.0))     # 1.2552725051033126 (base 10)
```

### 4. `math.sin(x)` — Sine
Returns the sine of `x`, where `x` is expressed in radians.
```python
angle = math.pi / 2
print(math.sin(angle))   # 1.0
```

### 5. `math.factorial(x)` — Factorial
Returns the factorial of a non-negative integer `x`.
```python
print(math.factorial(5))    # 120
```

### Conclusion
The `math` module centralizes commonly needed mathematical operations (roots, powers, logarithms, trigonometric functions, factorials, etc.), sparing the programmer from implementing these algorithms manually.

---

## Question 4
**Question:** Explain the following: (a) dir() and help() function (b) Composite of functions.

**Answer:**

### (a) `dir()` and `help()` Functions

**`dir()` Function**
`dir()` takes an object (such as a module) as an argument and returns a list of strings naming all the members (functions, variables, sub-modules) defined in that object. It is a useful tool to explore what a module offers.
```python
import math
print(dir(math))
# ['acos', 'acosh', ..., 'pi', 'pow', 'sin', 'sqrt', ...]
```

**`help()` Function**
`help()` invokes Python's built-in help system, displaying detailed documentation about the object passed to it — such as its purpose, parameters and usage.
```python
import math
help(math.sqrt)
# Help on built-in function sqrt in module math:
# sqrt(x)
#     Return the square root of x.
```

### (b) Composition of Functions
Composition refers to using the return value of one function as the input (argument) to another function, mirroring the mathematical notation `f(g(x))`.
```python
import math

angle = 0
x = math.sin(angle + math.pi / 4)   # inner expression evaluated first, then passed to sin
print(x)

y = math.exp(math.log(10.0))        # log(10.0) is computed first, then used as argument to exp
print(y)
```

### Explanation
In composition, the interpreter always evaluates the innermost expression or function call first; the resulting value is then supplied as the argument to the outer function. This allows complex expressions to be built up from simpler function calls, exactly as in mathematics.

### Conclusion
`dir()` and `help()` are introspection tools that let a programmer explore unfamiliar modules/functions, while function composition is a technique for combining multiple functions into a single expression by nesting calls.

---

## Question 5
**Question:** With a syntax and an example, explain the user-defined function.

**Answer:**

### Definition
A user-defined function is a function created by the programmer (as opposed to Python's built-in functions) to perform a specific, custom task. It is defined using the `def` keyword.

### Syntax
```python
def function_name(parameters):
    """function_docstring"""
    statement(s)
    return [expression]
```
- The function block begins with the keyword `def`, followed by the function name and a parenthesized, comma-separated list of parameters (optional).
- The header line ends with a colon `:`.
- The docstring (optional) documents the function's purpose.
- The `return` statement (optional) sends a value back to the caller; if omitted, the function returns `None` by default.

### Example
```python
def add_numbers(a, b):
    """This function returns the sum of two numbers"""
    result = a + b
    return result

# Function call
total = add_numbers(15, 25)
print("Sum is:", total)     # Sum is: 40
```

### Explanation
When `add_numbers(15, 25)` is called, the values `15` and `25` are passed as arguments and assigned to the parameters `a` and `b`. The function body computes their sum and returns it via the `return` statement, which is then stored in the variable `total` and displayed.

### Conclusion
User-defined functions allow a programmer to encapsulate any custom logic as a reusable, named unit, which can then be invoked repeatedly from anywhere in the program.

---

## Question 6
**Question:** With an example, explain the types of formal arguments using which a function can be called.

**Answer:**

### Definition
Formal arguments (parameters) are the values that a function accepts when called. Python supports four types of formal arguments:

### 1. Required Arguments
Arguments must be passed to the function in the exact positional order and their number must exactly match the number of parameters defined.
```python
def print_info(name, age):
    print("Name:", name, "Age:", age)

print_info("John", 25)     # Name: John Age: 25
```

### 2. Keyword Arguments
The caller identifies arguments by the parameter's name rather than position, allowing arguments to be passed out of order.
```python
def print_info(name, age):
    print("Name:", name, "Age:", age)

print_info(age=25, name="John")    # Name: John Age: 25
```

### 3. Default Arguments
A default value is assigned to a parameter in the function definition; if the caller does not supply a value for that parameter, the default value is used.
```python
def print_info(name, age=18):
    print("Name:", name, "Age:", age)

print_info("John")             # Name: John Age: 18 (default used)
print_info("John", 25)         # Name: John Age: 25 (default overridden)
```

### 4. Variable-Length Arguments
Used when the number of arguments to be passed is not known in advance. An asterisk (`*`) before the parameter name collects extra positional arguments into a tuple.
```python
def print_info(arg1, *vartuple):
    print("First argument:", arg1)
    for var in vartuple:
        print("Additional argument:", var)

print_info(10, 20, 30, 40)
```

### Conclusion
These four argument types give Python's functions great flexibility — from strict positional calling to open-ended, variable-length calling — allowing a single function definition to be used in many different calling styles.

---

## Question 7
**Question:** Discuss the following: (a) Function call (b) The return statement.

**Answer:**

### (a) Function Call
A function call is the statement that invokes (executes) a previously defined function using its name followed by parentheses containing any required arguments. When a function is called, control is transferred from the calling statement to the function body; once the function finishes executing, control returns to the statement immediately following the call.
```python
def multiply(a, b):
    return a * b

result = multiply(4, 3)    # function call
print(result)               # 12
```
A function can also be called from within another function:
```python
def new_print():
    multiply(2, 5)
    multiply(3, 3)
```

### (b) The `return` Statement
The `return` statement is used to exit a function and optionally send a value back to the caller. If the function does not need to return any value, `return` can be used without an expression (or omitted entirely, in which case the function implicitly returns `None`). A function may return more than one value by separating them with commas — Python automatically packs them into a tuple.
```python
def divide(a, b):
    quotient = a // b
    remainder = a % b
    return quotient, remainder    # returns a tuple

q, r = divide(20, 3)
print("Quotient:", q, "Remainder:", r)
```

### Conclusion
A function call is the trigger that begins execution of a function's body, while the `return` statement is the mechanism through which the function communicates a result (or simply signals completion) back to the point from which it was called.

---

## Question 8
**Question:** With a syntax and an example, explain the anonymous function. Write a python program to find the largest of two numbers.

**Answer:**

### Anonymous (Lambda) Function

**Definition**
An anonymous function is a function defined without a name, using the `lambda` keyword instead of `def`. It can accept any number of arguments but consists of only a **single expression**, whose value is implicitly returned. Because it has no name, it is typically assigned to a variable or passed directly as an argument to another function.

**Syntax**
```python
lambda arg1[, arg2, ..., argn]: expression
```

**Example**
```python
mult = lambda val1, val2: val1 * val2
print("Value:", mult(20, 40))     # Value: 800
```

### Program to Find the Largest of Two Numbers Using a Lambda Function
```python
# Program to find the largest of two numbers using a lambda function
largest = lambda a, b: a if a > b else b

x = float(input("Enter first number: "))
y = float(input("Enter second number: "))

print("The largest number is:", largest(x, y))
```

### Explanation
The lambda function `largest` takes two arguments `a` and `b` and evaluates the conditional expression `a if a > b else b`, which returns `a` when it is greater, and `b` otherwise. Unlike a regular `def` function, the lambda has no name of its own and is limited to a single expression, making it ideal for short, throwaway operations.

---

## Question 9
**Question:** Write an algorithm and a python program to find the factorial of a number using user-defined function.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Define function factorial(n)
           Set fact = 1
           For i = 1 to n
               fact = fact * i
           Return fact
Step 3: Read number N (main program)
Step 4: Call factorial(N) and store result
Step 5: Display result
Step 6: Stop
```

### Python Code
```python
# Program to find factorial of a number using a user-defined function
def factorial(n):
    fact = 1
    for i in range(1, n + 1):
        fact = fact * i        # multiply running product by each integer
    return fact

num = int(input("Enter a number: "))
print("Factorial of", num, "is", factorial(num))
```

### Explanation
The function `factorial()` accepts one parameter `n` and iteratively multiplies numbers from 1 to `n` to compute `n!`. The main part of the program simply reads the input number, calls the function, and displays the returned value — demonstrating separation of logic (inside the function) from the driver code.

---

## Question 10
**Question:** Write an algorithm and a python program to find the sum of digits of a given number using user-defined function.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Define function sum_digits(n)
           Set sum = 0
           While n > 0
               digit = n % 10
               sum = sum + digit
               n = n // 10
           Return sum
Step 3: Read number N (main program)
Step 4: Call sum_digits(N) and store result
Step 5: Display result
Step 6: Stop
```

### Python Code
```python
# Program to find the sum of digits of a number using a user-defined function
def sum_digits(n):
    total = 0
    while n > 0:
        digit = n % 10        # extract last digit
        total = total + digit
        n = n // 10           # remove last digit
    return total

num = int(input("Enter a number: "))
print("Sum of digits of", num, "is", sum_digits(num))
```

### Explanation
Inside the function, a `while` loop repeatedly extracts the last digit of `n` using the modulus operator (`% 10`) and adds it to the accumulator `total`. The last digit is then removed from `n` using floor division (`// 10`). The loop continues until `n` becomes zero, at which point `total` holds the sum of all digits.

---

## Question 11
**Question:** Write a flowchart and a python program to find the GCD and LCM of two integers using user-defined function.

**Answer:**

### Flowchart (described)
```
Start -> Read a, b -> Call gcd(a,b) -> Call lcm(a,b,gcd_value) -> Print GCD, LCM -> Stop
gcd(a,b): while b != 0: a,b = b, a % b ; return a
lcm(a,b,g): return (a * b) // g
```

### Python Code
```python
# Program to find GCD and LCM of two integers using user-defined functions

def gcd(a, b):
    while b != 0:               # Euclid's algorithm
        a, b = b, a % b
    return a

def lcm(a, b, g):
    return (a * b) // g          # LCM = (a * b) / GCD

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

g = gcd(num1, num2)
l = lcm(num1, num2, g)

print("GCD of", num1, "and", num2, "is", g)
print("LCM of", num1, "and", num2, "is", l)
```

### Explanation
The `gcd()` function implements Euclid's algorithm: it repeatedly replaces `(a, b)` with `(b, a % b)` until `b` becomes 0, at which point `a` holds the greatest common divisor. Since the product of two numbers equals the product of their GCD and LCM, the `lcm()` function computes the LCM as `(a * b) // gcd`.

---

## Question 12
**Question:** Write a flowchart and a python program to find whether the number is palindrome or not using user-defined function.

**Answer:**

### Flowchart (described)
```
Start -> Read N -> Call is_palindrome(N) -> reverse digits of N -> compare with original
     -> Yes: Print "Palindrome"   No: Print "Not Palindrome" -> Stop
```

### Python Code
```python
# Program to check whether a number is a palindrome using a user-defined function

def is_palindrome(n):
    original = n
    reverse = 0
    while n > 0:
        digit = n % 10
        reverse = reverse * 10 + digit
        n = n // 10
    return original == reverse

num = int(input("Enter a number: "))

if is_palindrome(num):
    print(num, "is a Palindrome number")
else:
    print(num, "is not a Palindrome number")
```

### Explanation
The function `is_palindrome()` reverses the given number using the standard digit-extraction technique (`% 10` and `// 10`) and compares the reversed value with the original. It returns a Boolean value, which the calling code uses to print the appropriate message.

---

## Question 13
**Question:** Write an algorithm and a python program to compute all the roots of a quadratic equation by accepting the non-zero coefficients. Print appropriate messages.

**Answer:**

### Formula
For `ax² + bx + c = 0`, the discriminant `D = b² - 4ac` determines the nature of the roots:
```
Roots = (-b ± sqrt(D)) / (2a)
```

### Algorithm
```
Step 1: Start
Step 2: Read coefficients a, b, c (a != 0)
Step 3: Compute D = b*b - 4*a*c
Step 4: If D > 0 then
            root1 = (-b + sqrt(D)) / (2*a)
            root2 = (-b - sqrt(D)) / (2*a)
            Display "Real and distinct roots", root1, root2
        Else if D == 0 then
            root1 = root2 = -b / (2*a)
            Display "Real and equal roots", root1
        Else
            realpart = -b / (2*a)
            imagpart = sqrt(-D) / (2*a)
            Display "Complex roots", realpart, "+/-", imagpart, "i"
Step 5: Stop
```

### Python Code
```python
import math

# Program to compute the roots of a quadratic equation ax^2 + bx + c = 0
a = float(input("Enter coefficient a (non-zero): "))
b = float(input("Enter coefficient b: "))
c = float(input("Enter coefficient c: "))

d = (b * b) - (4 * a * c)     # discriminant

if d > 0:
    root1 = (-b + math.sqrt(d)) / (2 * a)
    root2 = (-b - math.sqrt(d)) / (2 * a)
    print("Roots are real and distinct:", root1, "and", root2)
elif d == 0:
    root1 = -b / (2 * a)
    print("Roots are real and equal:", root1)
else:
    real = -b / (2 * a)
    imag = math.sqrt(-d) / (2 * a)
    print("Roots are complex:", real, "+", imag, "i", "and", real, "-", imag, "i")
```

### Explanation
The discriminant `D = b² - 4ac` decides the nature of the roots: positive gives two distinct real roots, zero gives two equal real roots, and negative gives a pair of complex conjugate roots. The program branches on the sign of `D` and applies the quadratic formula accordingly, printing an appropriate descriptive message in each case.

---

## Question 14
**Question:** Write a flowchart and a python program to input N Real Numbers and to find mean, variance and standard deviation using appropriate formula.

**Answer:**

### Formulas
```
Mean (x̄)      = (Σxi) / N
Variance (σ²) = (Σ(xi - x̄)²) / N
Std. Deviation (σ) = sqrt(Variance)
```

### Flowchart (described)
```
Start -> Read N -> Read N numbers into list -> Compute mean
      -> Compute variance using mean -> Compute std dev = sqrt(variance)
      -> Print mean, variance, std dev -> Stop
```

### Python Code
```python
import math

# Program to find mean, variance and standard deviation of N real numbers
n = int(input("Enter the number of values (N): "))
numbers = []

for i in range(n):
    value = float(input("Enter value " + str(i + 1) + ": "))
    numbers.append(value)

mean = sum(numbers) / n

variance = sum((x - mean) ** 2 for x in numbers) / n
std_dev = math.sqrt(variance)

print("Mean is:", mean)
print("Variance is:", variance)
print("Standard Deviation is:", std_dev)
```

### Explanation
The program first reads `N` real numbers into a list. The **mean** is the average of all values. The **variance** is the average of the squared deviations of each value from the mean, measuring how spread out the data is. The **standard deviation**, obtained by taking the square root of the variance, expresses this spread in the same unit as the original data.

---

## Question 15
**Question:** Write an algorithm and a python program to generate and print the first 'N' Fibonacci numbers such that Fn = F(n-1) + F(n-2) where n>2.

**Answer:**

### Algorithm
```
Step 1: Start
Step 2: Read N
Step 3: Set F0 = 0, F1 = 1
Step 4: Display F0, F1
Step 5: For i = 3 to N
            Fn = F0 + F1
            Display Fn
            F0 = F1
            F1 = Fn
Step 6: Stop
```

### Python Code
```python
# Program to generate and print the first N Fibonacci numbers
n = int(input("Enter the value of N: "))

f0, f1 = 0, 1

print("Fibonacci Series:")
if n >= 1:
    print(f0, end=" ")
if n >= 2:
    print(f1, end=" ")

for i in range(3, n + 1):
    fn = f0 + f1        # Fn = F(n-1) + F(n-2)
    print(fn, end=" ")
    f0, f1 = f1, fn      # shift the window forward
```

### Explanation
The first two terms of the Fibonacci sequence are defined as 0 and 1. From the third term onward, each term is the sum of the previous two terms (`Fn = F(n-1) + F(n-2)`). The program maintains only the last two computed terms (`f0` and `f1`), updating them after printing each new term, which makes the algorithm memory-efficient even for a large value of `N`.

---

# UNIT 4: Strings and Lists

## Question 1
**Question:** (a) What is string in python? Explain with an example. (b) Why is len function used in string? Give an example. Write a Python code to access the last letter of string with help of len function.

**Answer:**

### (a) String in Python
A **string** is one of Python's most popular data types; it is an ordered, immutable sequence of characters enclosed within single quotes (`'...'`), double quotes (`"..."`) or triple quotes (`'''...'''`/`"""..."""`, for multi-line strings). Since a string is made up of smaller individual characters, it is called a **compound data type**. Each character in a string has an index, starting from `0` for the first character.
```python
var1 = 'Hello Python!'
var2 = "Welcome to Python Programming!"
print(var1)     # Hello Python!
print(var2[0])  # W  (first character, index 0)
```

### (b) The `len()` Function
`len()` is a built-in function that, when applied to a string, returns the number of characters in it (including spaces and special characters). It is used whenever the length of a string needs to be determined dynamically — for example, to safely access the last character regardless of the string's actual size.
```python
# Program to access the last letter of a string using the len() function
var = "Hello Python!"
length = len(var)
last_letter = var[length - 1]     # index of last character is length - 1
print("Length of string:", length)
print("Last letter:", last_letter)
```

### Explanation
Since Python indices start at `0`, the last character of a string of length `L` is located at index `L - 1`. The program therefore computes `length = len(var)` and then accesses `var[length - 1]` to retrieve the last character (equivalently, `var[-1]` could be used with negative indexing).

---

## Question 2
**Question:** Explain the concept of slicing in Python strings. Write a Python program that demonstrates how to use string slicing to: (1) Extract the first 5 characters. (2) Reverse the string using slicing. (3) Extract every second character. (4) Extract a substring from the 3rd to the 8th character.

**Answer:**

### Concept of Slicing
Slicing is the process of extracting a sub-part (slice) of a string using the syntax `string[start:stop:step]`. It returns the characters from index `start` up to (but **not including**) index `stop`, advancing by `step` each time (default step is 1). Omitting `start` defaults to the beginning of the string, and omitting `stop` defaults to the end.

### Python Program
```python
# Program demonstrating various string slicing operations
s = "PythonProgramming"

# 1. Extract the first 5 characters
first_five = s[0:5]
print("First 5 characters:", first_five)

# 2. Reverse the string using slicing
reversed_str = s[::-1]
print("Reversed string:", reversed_str)

# 3. Extract every second character
alternate_chars = s[::2]
print("Every second character:", alternate_chars)

# 4. Extract substring from 3rd to 8th character (index 2 to 7)
substring = s[2:8]
print("Substring (3rd to 8th character):", substring)
```

### Explanation
- `s[0:5]` returns characters at indices 0–4 (the first five characters).
- `s[::-1]` uses a step of `-1` with no explicit start/stop, which traverses the string from end to start, effectively reversing it.
- `s[::2]` uses a step of `2`, returning every alternate character starting from index 0.
- `s[2:8]` returns the substring from index 2 up to (but excluding) index 8, i.e., the 3rd through the 8th character.

---

## Question 3
**Question:** With an example elaborate the usage of different string formatting operators in python.

**Answer:**

### Definition
Python strings support a unique built-in operator, the **`%` (modulo) operator**, known as the **String Formatting Operator**, which substitutes values into a format string using conversion specifiers (similar to `printf` in C).

### Common Format Symbols

| Symbol | Conversion |
|---|---|
| `%s` | String |
| `%d` / `%i` | Signed decimal integer |
| `%u` | Unsigned decimal integer |
| `%c` | Character |
| `%o` | Octal integer |
| `%x` / `%X` | Hexadecimal integer (lower/upper case) |
| `%f` | Floating point number |
| `%e` / `%E` | Exponential notation |

### Example
```python
print("My name is %s and age is %d years." % ("John", 26))
print("The first letter of %s is %c" % ("python", "p"))
print("The sum = %d" % (-15))
print("%o is the octal equivalent of %d" % (9, 9))
print("%x is the hexadecimal equivalent of %d" % (12, 12))
print("%e is the exponential equivalent of %f" % (8.98354, 8.98354))
```

**Output**
```
My name is John and age is 26 years.
The first letter of python is p
The sum = -15
11 is the octal equivalent of 9
c is the hexadecimal equivalent of 12
8.983540e+00 is the exponential equivalent of 8.983540
```

### Explanation
Each `%` specifier inside the string acts as a placeholder that is replaced, in order, by the corresponding value supplied in the tuple following the `%` operator. The type of specifier (`%s`, `%d`, `%f`, etc.) determines how the corresponding value is converted and displayed.

### Conclusion
The `%` string-formatting operator provides a concise, C-style way to embed variable values inside strings with precise control over their representation (decimal, hexadecimal, exponential, etc.).

---

## Question 4
**Question:** What is list? Write a python program to find: (i) average of elements in the list (ii) Sort the elements in the list (iii) Remove given element using built in list method.

**Answer:**

### Definition of List
A **list** is an ordered, mutable, indexable collection of items enclosed in square brackets `[ ]`, where the items may be of the same or different data types. Lists are one of the most versatile compound data types in Python.
```python
lst = [10, 20, 30, 40]
```

### Python Program
```python
# Program demonstrating average, sorting and element removal in a list
numbers = [45, 12, 78, 34, 90, 23]

# (i) Average of elements
average = sum(numbers) / len(numbers)
print("Average of list elements:", average)

# (ii) Sort the elements in the list
numbers.sort()                    # sorts in ascending order, in place
print("Sorted list:", numbers)

# (iii) Remove a given element using the remove() method
numbers.remove(34)                # removes the first occurrence of the value 34
print("List after removing 34:", numbers)
```

### Explanation
- `sum(numbers) / len(numbers)` computes the average by dividing the total of all elements by the count of elements.
- The built-in `sort()` method rearranges the elements of the list in ascending order in place.
- The built-in `remove(item)` method searches for the first occurrence of the specified value and deletes it from the list.

---

## Question 5
**Question:** List out the Built-in List operators in Python and Explain each with an example.

**Answer:**

### Built-in List Operators

**1. Concatenation Operator (`+`)**
Combines two lists into a single new list.
```python
list1 = [10, 20, 30]
list2 = [40, 50]
print(list1 + list2)     # [10, 20, 30, 40, 50]
```

**2. Repetition Operator (`*`)**
Repeats the elements of a list a specified number of times.
```python
list1 = [1, 2, 3]
print(list1 * 3)          # [1, 2, 3, 1, 2, 3, 1, 2, 3]
```

**3. Membership Operator (`in` / `not in`)**
Checks whether a given value exists (or does not exist) within the list; returns a Boolean.
```python
lst = ["Hello", "Python", "Program"]
print("Python" in lst)      # True
print("World" not in lst)   # True
```

**4. Slicing Operator (`[:]`)**
Extracts a sub-list from the original list based on a start and stop index.
```python
lst = [10, 20, 30, 40, 50]
print(lst[1:4])   # [20, 30, 40]
```

**5. Indexing Operator (`[]`)**
Accesses a single element of the list at the specified index.
```python
lst = [10, 20, 30]
print(lst[0])      # 10
```

### Conclusion
These operators — concatenation, repetition, membership, slicing and indexing — mirror the operators available on strings, since a list is likewise treated as an ordered sequence in Python.

---

## Question 6
**Question:** Write a python program to check whether the given string is palindrome or not.

**Answer:**

```python
# Program to check whether a string is a palindrome
s = input("Enter a string: ")

reversed_s = s[::-1]        # reverse the string using slicing

if s == reversed_s:
    print(s, "is a Palindrome")
else:
    print(s, "is not a Palindrome")
```

### Explanation
The program reverses the input string using extended slicing `s[::-1]`, which traverses the string from the last character to the first. It then compares the reversed string with the original; if both are identical, the string reads the same forwards and backwards and is therefore a palindrome.

---

## Question 7
**Question:** Explain the concept of immutability in Python strings. Write a Python program to demonstrate the immutability of strings. Include examples to show: (1) What happens when you try to modify a string directly. (2) How strings can be modified indirectly using string operations (like concatenation and slicing).

**Answer:**

### Concept of Immutability
Strings in Python are **immutable**, meaning that once a string object is created, none of its individual characters can be changed, added or removed in place. Any operation that appears to "modify" a string actually creates and returns a brand-new string object, leaving the original string unchanged.

### Python Program
```python
# Demonstrating immutability of strings

var = "hello python"

# 1. Attempting to modify a string directly
try:
    var[0] = "H"          # this will raise an error
except TypeError as e:
    print("Error:", e)

# 2. Modifying strings indirectly using concatenation and slicing
new_var = "H" + var[1:]    # slice out everything except the first char, then concatenate
print("Original string:", var)
print("New string:", new_var)
```

**Output**
```
Error: 'str' object does not support item assignment
Original string: hello python
New string: Hello python
```

### Explanation
1. Direct assignment to an index of a string, `var[0] = "H"`, raises a `TypeError`, because strings do not support item assignment.
2. To achieve a similar effect, the program slices out the substring from index 1 onward (`var[1:]`) and concatenates it with the new first character (`"H"`), producing an entirely new string object `new_var`, while the original `var` remains completely unchanged.

### Conclusion
Immutability ensures that a string's value is stable and safe to share across a program, at the cost of requiring the creation of a new object whenever an "edited" version of the string is needed.

---

## Question 8
**Question:** Explain Python string handling methods with examples: count(), find(), isalpha(), max(), replace().

**Answer:**

### 1. `count(str, beg, end)`
Returns the number of times a substring occurs within the string (optionally within a given range).
```python
s = "banana"
print(s.count("a"))       # 3
```

### 2. `find(str, beg, end)`
Returns the lowest index at which the substring is found; returns `-1` if the substring is not found.
```python
s = "Hello Python"
print(s.find("Python"))   # 6
print(s.find("Java"))     # -1
```

### 3. `isalpha()`
Returns `True` if the string contains at least one character and all characters are alphabetic; otherwise returns `False`.
```python
print("Python".isalpha())     # True
print("Python3".isalpha())    # False
```

### 4. `max(str)`
Returns the character with the maximum (alphabetically highest) value in the string.
```python
print(max("Python"))     # y
```

### 5. `replace(old, new[, max])`
Returns a copy of the string in which all (or at most `max`) occurrences of `old` are replaced with `new`.
```python
s = "I like Java"
print(s.replace("Java", "Python"))   # I like Python
```

### Conclusion
Python's rich set of built-in string methods allows searching (`find`, `count`), validation (`isalpha`), comparison (`max`) and transformation (`replace`) of string data without writing any custom logic.

---

## Question 9
**Question:** Using string slicing operation write python program to reverse each word in a given string (eg: input: "hello how are you", output: "olleh woh era uoy").

**Answer:**

```python
# Program to reverse each word in a string using slicing
sentence = input("Enter a sentence: ")
words = sentence.split()           # split the sentence into a list of words

reversed_words = []
for word in words:
    reversed_words.append(word[::-1])    # reverse each word using slicing

result = " ".join(reversed_words)         # join the reversed words with a space
print("Output:", result)
```

**Sample Run**
```
Enter a sentence: hello how are you
Output: olleh woh era uoy
```

### Explanation
The sentence is first split into individual words using `split()` (which by default splits on whitespace). Each word is then reversed independently using the slice `word[::-1]`, and the reversed words are collected into a new list. Finally, `" ".join(reversed_words)` reassembles the reversed words back into a single sentence, separated by spaces — thereby reversing every word while keeping the word order unchanged.

---

## Question 10
**Question:** Explain how to traverse a string in Python. Provide code examples for each of the following types of string traversal: (1) Using a for loop (2) Using string indexing (3) Using while loop with an index variable.

**Answer:**

### Concept of String Traversal
Traversal refers to visiting every character of a string, one at a time, typically to process or display each character. Python allows traversal using a `for` loop (the most direct/Pythonic way), explicit indexing, or a `while` loop with a manually managed index variable.

### 1. Using a `for` Loop
```python
s = "Python"
for ch in s:
    print(ch)
```
Here, each character of `s` is automatically assigned to `ch` in turn, without needing an explicit index.

### 2. Using String Indexing (with `range()` and `len()`)
```python
s = "Python"
for i in range(len(s)):
    print(s[i])
```
Here, `range(len(s))` generates the valid index positions `0` to `len(s)-1`, and `s[i]` accesses the character at each index explicitly.

### 3. Using a `while` Loop with an Index Variable
```python
s = "Python"
i = 0
while i < len(s):
    print(s[i])
    i = i + 1
```
Here, the index variable `i` is initialized manually, the loop condition checks that `i` is within bounds, and `i` is incremented explicitly at the end of each iteration.

### Conclusion
All three methods achieve the same result — visiting every character of the string — but the `for` loop with direct iteration (method 1) is the most concise and Pythonic, whereas methods 2 and 3 are useful when the index value itself is needed inside the loop body.

---

## Question 11
**Question:** Write a Python program to demonstrate various string functions and operations.

**Answer:**

```python
# Program demonstrating various string functions and operations
s = "  Python Programming  "

print("Original string  :", repr(s))
print("upper()          :", s.upper())
print("lower()           :", s.lower())
print("strip()           :", s.strip())          # removes leading/trailing spaces
print("len()             :", len(s))
print("replace()         :", s.replace("Python", "Java"))
print("split()           :", s.split())
print("find('Prog')      :", s.find("Prog"))
print("count('m')        :", s.count("m"))
print("startswith('  P') :", s.startswith("  P"))
print("Concatenation     :", "Hello" + " " + "World")
print("Repetition        :", "ab" * 3)
print("Slicing [2:8]     :", s[2:8])
print("Membership 'Prog' :", "Prog" in s)
```

### Explanation
This program illustrates a range of string capabilities: case conversion (`upper`, `lower`), whitespace removal (`strip`), searching and counting (`find`, `count`), replacement (`replace`), splitting into a list of words (`split`), the concatenation (`+`) and repetition (`*`) operators, slicing, and the membership operator (`in`) — together covering the most commonly used string operations in Python.

---

## Question 12
**Question:** List and Explain different methods to delete an element from a list with suitable Python syntax and programming examples.

**Answer:**

### Methods to Delete Elements from a List

**1. `pop()` Method**
Deletes the element at the specified index and **returns** the deleted value for further use. If no index is given, it removes and returns the last element.
```python
lst = [10, 20, 30, 40]
removed = lst.pop(2)
print(lst)       # [10, 20, 40]
print(removed)   # 30
```

**2. `del` Statement**
Deletes the element at the given index (or a slice of elements), but does **not** return the deleted value.
```python
lst = ['w', 'x', 'y', 'z']
del lst[1]
print(lst)        # ['w', 'y', 'z']

lst2 = [1, 2, 3, 4, 5, 6]
del lst2[1:3]     # deletes multiple elements using slicing
print(lst2)        # [1, 4, 5, 6]
```

**3. `remove()` Method**
Deletes the **first occurrence** of a specified value (used when the value, not the index, is known).
```python
lst = [10, 20, 30, 40]
lst.remove(20)
print(lst)     # [10, 30, 40]
```

**4. `clear()` Method**
Removes all elements from the list at once, leaving an empty list.
```python
lst = [1, 2, 3]
lst.clear()
print(lst)      # []
```

### Comparison Table

| Method | Requires | Returns Value? | Deletes |
|---|---|---|---|
| `pop(index)` | Index | Yes | Single element |
| `del list[index]` | Index | No | Single element or slice |
| `remove(value)` | Value | No | First matching element |
| `clear()` | — | No | All elements |

### Conclusion
`pop()` is preferred when the removed value is needed afterwards, `del` is used for direct positional (or slice-based) deletion, `remove()` is used when only the value (not its position) is known, and `clear()` empties the list entirely.

---

## Question 13
**Question:** Explain lists in Python. Discuss the following concepts with code examples: (1) List creation and initialization (2) Accessing and modifying elements of a list (3) Iterating through a list using for loop.

**Answer:**

### Introduction to Lists
A list is an ordered, mutable, indexable collection of items, defined using square brackets `[ ]`, capable of storing items of different data types (including nested lists).

### 1. List Creation and Initialization
```python
list1 = [2, -1, 0, -2, 8]                      # list of integers
list2 = ['python', 5.5, 8]                       # mixed data types
list3 = ['python', 5.6, [20, 40]]                # nested list
empty_list = []                                   # empty list
```

### 2. Accessing and Modifying Elements of a List
```python
lst = [10, 20, 30, 40]

print(lst[0])       # 10   (accessing first element)
print(lst[-1])      # 40   (accessing last element using negative index)

lst[2] = 100         # modifying the 3rd element (lists are mutable)
print(lst)            # [10, 20, 100, 40]
```

### 3. Iterating Through a List Using `for` Loop
```python
lst = ['a', 'b', 'c', 'd']

for item in lst:
    print(item)

# Iterating with index (to also modify while iterating)
for i in range(len(lst)):
    print(i, "->", lst[i])
```

### Conclusion
Lists provide flexible creation (with mixed types and nesting), direct indexed access with the ability to modify elements in place (mutability), and straightforward iteration via the `for` loop — making them one of the most frequently used data structures in Python.

---

## Question 14
**Question:** Explain the two methods of copying list in python with suitable code.

**Answer:**

### Why Simple Assignment Does Not Copy a List
```python
list_original = [1, 2, 3, 4]
list_copy = list_original       # NOT a copy — both point to the same list object

list_original.append(10)
print(list_copy)                 # [1, 2, 3, 4, 10] -- also changed!
```
Here, `list_copy` is merely another name (reference) pointing to the *same* list object as `list_original`; modifying one affects the other.

### Method 1: Using the Slice Operator `[:]`
```python
list_original = [1, 2, 3, 4]
list_copy = list_original[:]      # creates a new, independent list

list_original.append(10)
print(list_original)               # [1, 2, 3, 4, 10]
print(list_copy)                    # [1, 2, 3, 4]  -- unaffected
```

### Method 2: Using the Built-in `copy()` Function
```python
from copy import copy

list_original = [1, 2, 3, 4]
list_copy = copy(list_original)     # creates a new, independent list

list_original.append(10)
print(list_copy)                     # [1, 2, 3, 4]  -- unaffected
```

### Conclusion
Both the slice operator `[:]` and the `copy()` function from the `copy` module create a genuinely new list object with the same elements, so that subsequent changes to the original list do not propagate to the copy — unlike plain assignment (`=`), which merely creates an additional reference to the same list.

---

## Question 15
**Question:** With suitable Python programming examples Explain the following Built-in List Methods: (i) index method (ii) extend method (iii) append method.

**Answer:**

### (i) `index()` Method
Returns the index of the **first occurrence** of the specified item in the list. If the item appears more than once, the lowest index is returned; raises a `ValueError` if the item is not found.
```python
lst = [10, 20, 30, 20, 40]
print(lst.index(20))     # 1 (first occurrence)
```

### (ii) `extend()` Method
Adds all the elements of a given sequence (e.g., another list) to the **end** of the current list, effectively behaving like concatenation but modifying the list in place.
```python
list1 = ['x', 'y', 'z']
list2 = [1, 2, 3]
list1.extend(list2)
print(list1)     # ['x', 'y', 'z', 1, 2, 3]
```

### (iii) `append()` Method
Adds a single item to the end of the existing list. Unlike `extend()`, if a list is passed to `append()`, the entire list is added as one nested element rather than merged.
```python
lst = [1, 2, 3, 4]
lst.append(0)
print(lst)     # [1, 2, 3, 4, 0]

lst.append([5, 6])
print(lst)     # [1, 2, 3, 4, 0, [5, 6]]  -- added as a single nested list
```

### Comparison Table

| Method | Purpose | Effect on argument list |
|---|---|---|
| `append(item)` | Adds one item (or one list as a single element) | Nested as-is |
| `extend(seq)` | Adds every element of `seq` individually | Merged element-by-element |
| `index(item)` | Finds position of first occurrence | Not applicable (search operation) |

### Conclusion
`append()` and `extend()` are both used to add data to a list, but differ in whether the added sequence is nested or merged; `index()`, in contrast, is a search operation used to locate an existing element's position.

---

# UNIT 5: Tuples, Dictionary, Classes & Objects

## Question 1
**Question:** (a) Define python tuples? With example explain how to create tuples. (b) With an example illustrate the concept of Accessing Values in tuples and deleting tuple elements.

**Answer:**

### (a) Definition and Creation of Tuples
A **tuple** is an ordered sequence of items of possibly different data types, similar to a list, but enclosed within **parentheses `()`** instead of square brackets, and separated by commas. The key distinguishing property of a tuple is that it is **immutable** — once created, its elements cannot be changed, added or removed.

**Creating Tuples**
```python
t1 = (4, 2, 9, 1)                       # tuple of integers
t2 = (2, 30, "Python", 5.8, "Program")   # tuple with mixed data types
t3 = ("Python", [1, 4, 2], ["john", 3.9])  # nested tuple
t4 = 4.9, 6, "house"                      # tuple without parentheses
t5 = ("home",)                            # single-element tuple (trailing comma required)
```
**Note:** `("home")` without a trailing comma is treated as a plain string, not a tuple; the comma is what makes it a tuple.

### (b) Accessing Values and Deleting Tuple Elements

**Accessing Values**
Values in a tuple are accessed using the index number in square brackets, or via slicing.
```python
tup = ('Physics', 'Chemistry', 'Mathematics')
print(tup[0])       # Physics
print(tup[1:3])      # ('Chemistry', 'Mathematics')
```

**Deleting Tuple Elements**
Because tuples are immutable, individual elements **cannot** be deleted. However, the entire tuple object can be deleted using the `del` statement.
```python
tup = (10, 20, 30)
del tup            # deletes the entire tuple object
print(tup)          # NameError: name 'tup' is not defined
```

### Conclusion
Tuples provide a lightweight, immutable alternative to lists, useful whenever a fixed collection of values should not be modified after creation; while individual elements can be freely read via indexing/slicing, the tuple as a whole (not its parts) can only be removed using `del`.

---

## Question 2
**Question:** What are the different built-in functions that are used in Tuple? Explain with example.

**Answer:**

### Built-in Functions for Tuples

| Function | Description |
|---|---|
| `len(tuple)` | Returns the number of elements in the tuple |
| `max(tuple)` | Returns the largest element in the tuple |
| `min(tuple)` | Returns the smallest element in the tuple |
| `tuple(seq)` | Converts a given sequence (e.g. a list) into a tuple |
| `zip(t1, t2)` | Combines elements from two (or more) tuples pairwise into a list of tuples |
| `sum(tuple)` | Returns the sum of numeric elements in the tuple |
| `sorted(tuple)` | Returns a sorted list of the tuple's elements |

### Examples
```python
t1 = ('physics', 'chemistry', 'mathematics')
t2 = (10, 20, 30, 40, 50)

print(len(t1))          # 3
print(max(t2))           # 50
print(min(t2))           # 10
print(list(t1))           # ['physics', 'chemistry', 'mathematics']
print(zip(t1, t2))         # zip object -> list: [('physics',10),('chemistry',20),('mathematics',30)]
print(tuple([1, 2, 3]))     # (1, 2, 3)  -- converting a list to a tuple
```

### Conclusion
These built-in functions allow common operations — measuring length, finding extremes, converting to/from other sequence types, and pairing up multiple tuples — to be performed on tuples without writing any custom loops.

---

## Question 3
**Question:** Illustrate the different basic operations of tuples in Python with an example program.

**Answer:**

### Basic Tuple Operations

**1. Concatenation (`+`)** — joins two tuples into a new tuple.
**2. Repetition (`*`)** — repeats a tuple's elements a given number of times.
**3. Membership (`in` / `not in`)** — tests whether a value exists in the tuple.
**4. Iteration** — traverses a tuple's elements using a `for` loop.
**5. Slicing (`[:]`)** — extracts a sub-tuple.

### Example Program
```python
# Program illustrating basic tuple operations
t1 = (1, 2, 3, 4)
t2 = (5, 6, 7, 8)

# 1. Concatenation
print("Concatenation:", t1 + t2)

# 2. Repetition
print("Repetition:", ('ok',) * 3)

# 3. Membership
print("Membership (3 in t1):", 3 in t1)

# 4. Iteration
print("Iteration:")
for item in t1:
    print(item, end=" ")
print()

# 5. Slicing
print("Slicing t2[1:3]:", t2[1:3])
```

### Explanation
Each operation mirrors the corresponding list operation, but always produces new tuple objects (since tuples cannot be modified in place). Concatenation and repetition build new tuples; membership and iteration only read the existing tuple; and slicing extracts a portion as a new tuple.

---

## Question 4
**Question:** (a) Explain tuple assignment with example. (b) Program to input a tuple and to create another tuple that contains only even numbers from the given tuple.

**Answer:**

### (a) Tuple Assignment
Tuple assignment allows multiple variables on the left-hand side to be simultaneously assigned values from a tuple on the right-hand side, in a single statement — provided the number of variables exactly matches the number of elements in the tuple.
```python
student = ('221', 'Anil', 1971, 'Jaipur')
id_no, name, year, city = student     # tuple assignment

print(id_no)     # 221
print(name)       # Anil
```
A common application of tuple assignment is swapping two variables without a temporary variable:
```python
x, y = 3, 4
x, y = y, x       # tuple assignment based swap
print(x, y)         # 4 3
```

### (b) Program: Extracting Even Numbers from a Tuple
```python
# Program to create a new tuple containing only even numbers from a given tuple
input_tuple = tuple(int(x) for x in input("Enter numbers separated by space: ").split())

even_tuple = tuple(num for num in input_tuple if num % 2 == 0)

print("Original tuple:", input_tuple)
print("Tuple of even numbers:", even_tuple)
```

### Explanation
The program reads space-separated numbers, converts them into a tuple, and then uses a generator expression within `tuple(...)` to filter and retain only those elements whose remainder on division by 2 is zero (i.e., even numbers), producing a new tuple.

---

## Question 5
**Question:** (a) How is a tuple different from a list and what function is used to convert list to tuple? Explain.

**Answer:**

### Tuple vs List — Comparison Table

| Basis | List | Tuple |
|---|---|---|
| Syntax | Enclosed in square brackets `[ ]` | Enclosed in parentheses `( )` |
| Mutability | Mutable — elements can be changed, added, removed | Immutable — elements cannot be changed once created |
| Performance | Slightly slower due to mutability overhead | Faster, since immutability allows internal optimization |
| Use case | Suitable for data that may need modification | Suitable for fixed, constant collections of data |
| Methods available | Many (append, remove, sort, etc.) | Very few (count, index) since it cannot be modified |

### Converting a List to a Tuple
The built-in function **`tuple(seq)`** converts any sequence, including a list, into a tuple.
```python
my_list = [10, 20, 30, 40]
my_tuple = tuple(my_list)

print(my_tuple)          # (10, 20, 30, 40)
print(type(my_tuple))     # <class 'tuple'>
```

### Conclusion
The essential difference between a list and a tuple lies in mutability: a list can be freely modified after creation, while a tuple, once created, is fixed. The `tuple()` function provides a straightforward conversion path from a list to an equivalent, immutable tuple.

---

## Question 6
**Question:** (a) "Tuples are Immutable". Justify your answer. (b) Define a function that prints a tuple whose values are the cube of a number between 1 and 10 (both included).

**Answer:**

### (a) Justification: "Tuples are Immutable"
Once a tuple is created, none of its elements can be reassigned, added or deleted — attempting to do so raises a `TypeError`. This can be demonstrated as follows:
```python
tup = (12, 15, "Python", 2.3)
tup[2] = "Hello"     # attempt to modify the 3rd element
# TypeError: 'tuple' object does not support item assignment
```
Since Python explicitly disallows item assignment on a tuple object, and provides no built-in methods to add/remove elements (unlike lists, which have `append()`, `remove()`, etc.), this confirms that tuples are indeed immutable. If a "modified" version of a tuple's data is required, an entirely new tuple must be created.

### (b) Function to Print Cubes of Numbers 1 to 10
```python
# Function that returns a tuple of cubes of numbers from 1 to 10 (inclusive)
def cube_tuple():
    return tuple(i ** 3 for i in range(1, 11))

result = cube_tuple()
print("Tuple of cubes (1 to 10):", result)
```

### Explanation
The function `cube_tuple()` uses a generator expression inside `tuple(...)` to compute `i**3` for every `i` from 1 to 10 (using `range(1, 11)` since the upper bound of `range()` is exclusive), collecting all the cube values into a single immutable tuple that is then returned and printed.

---

## Question 7
**Question:** Define python Dictionary? With example explain the concept of Accessing Values in dictionary, updating dictionary and deleting dictionary elements.

**Answer:**

### Definition
A Python **dictionary** is an unordered collection of **key : value** pairs, enclosed in curly braces `{ }`. Each value is associated with a unique key; keys must be of an immutable type (string, number or tuple), while values can be of any data type.
```python
dict1 = {'name': 'John', 'age': 27}
```

### Accessing Values
Values are accessed using the key inside square brackets, or via the `get()` method (which returns `None`, instead of raising an error, if the key is absent).
```python
print(dict1['name'])         # John
print(dict1.get('age'))       # 27
print(dict1.get('address'))    # None (key not found)
```

### Updating a Dictionary
If the key already exists, assigning a new value updates it; if the key does not exist, a new key-value pair is added.
```python
dict1['age'] = 30                 # updates existing key
dict1['address'] = 'Alaska'        # adds new key-value pair
print(dict1)   # {'name': 'John', 'age': 30, 'address': 'Alaska'}
```

### Deleting Dictionary Elements
```python
dict1.pop('age')          # removes key 'age' and returns its value
del dict1['address']       # deletes a specific key-value pair
dict1.clear()               # removes all items, leaving an empty dictionary
del dict1                    # deletes the dictionary object itself
```

### Conclusion
Dictionaries provide fast, key-based access to data (unlike lists/tuples, which use positional indices), and — unlike tuples — are fully mutable, supporting updates and deletions at any point.

---

## Question 8
**Question:** With example explain the different properties of keys in the dictionary. Write a python program using a function that prints a dictionary where the keys are numbers between 1 and 4 (both included) and the values are cubes of the keys.

**Answer:**

### Properties of Dictionary Keys

**1. Keys Must Be Unique**
A dictionary cannot have two identical keys; if a duplicate key is assigned, the latest value overwrites the earlier one.
```python
d = {'Name': 'John', 'Name': 'Jinnie'}
print(d['Name'])     # Jinnie (the first value 'John' is lost)
```

**2. Keys Must Be Immutable**
Keys must be of an immutable type, such as string, number or tuple. Mutable types such as lists cannot be used as keys.
```python
d = {['Name']: 'John'}
# TypeError: unhashable type: 'list'
```

### Python Program: Dictionary of Cubes (Keys 1 to 4)
```python
# Function that prints a dictionary with keys 1-4 and values as their cubes
def cube_dict():
    d = {}
    for i in range(1, 5):
        d[i] = i ** 3
    return d

result = cube_dict()
print("Dictionary of cubes:", result)
```

**Output**
```
Dictionary of cubes: {1: 1, 2: 8, 3: 27, 4: 64}
```

### Explanation
The function builds an empty dictionary and, for every key from 1 to 4, stores the cube of that key as its associated value, thereby demonstrating both dictionary construction and the property that keys (here, simple integers) are unique and immutable.

---

## Question 9
**Question:** Develop a Python program to define a class called Rectangle that takes the length and breadth as its parameter and a method to compute its perimeter.

**Answer:**

```python
# Program defining a class Rectangle with a method to compute perimeter
class Rectangle:
    def __init__(self, length, breadth):
        self.length = length      # instance variable for length
        self.breadth = breadth     # instance variable for breadth

    def perimeter(self):
        return 2 * (self.length + self.breadth)

# Creating an object of class Rectangle
r1 = Rectangle(10, 5)
print("Perimeter of rectangle:", r1.perimeter())
```

**Output**
```
Perimeter of rectangle: 30
```

### Explanation
The `__init__()` method is Python's **constructor**, automatically invoked when a new object is created; it initializes the instance variables `length` and `breadth` with the values passed while creating the object. The `perimeter()` method then uses these stored attributes to compute and return the rectangle's perimeter using the formula `2 × (length + breadth)`. The keyword `self` refers to the specific object on which the method is invoked.

---

## Question 10
**Question:** (a) Develop a python program to Check if a Given Key Already Exists in Dictionary. (b) Develop a python program to delete a List of Keys in a Given Dictionary.

**Answer:**

### (a) Check if a Key Exists in a Dictionary
```python
# Program to check if a given key exists in a dictionary
d = {'a': 1, 'b': 2, 'c': 3}
key_to_check = input("Enter key to check: ")

if key_to_check in d:
    print("Key '" + key_to_check + "' exists in the dictionary")
else:
    print("Key '" + key_to_check + "' does not exist in the dictionary")
```
**Explanation:** The membership operator `in`, when applied to a dictionary, tests only against the dictionary's **keys** (not values), returning `True` if the key is present.

### (b) Delete a List of Keys from a Dictionary
```python
# Program to delete a list of keys from a given dictionary
d = {'a': 1, 'b': 2, 'c': 3, 'd': 4, 'e': 5}
keys_to_delete = ['b', 'd']

for key in keys_to_delete:
    if key in d:
        del d[key]          # delete the key if it exists

print("Dictionary after deletion:", d)
```
**Explanation:** The program iterates through the list of keys that need to be removed and, for each key present in the dictionary, uses the `del` statement to delete that key-value pair. Checking `if key in d` first prevents a `KeyError` in case a key in the deletion list does not actually exist in the dictionary.

---

## Question 11
**Question:** (a) With example explain the different operations in dictionary? (b) Program to input an integer n and to generate a dictionary that contains the pairs (i:i*i) where i ranges between 1 to n. Print the dictionary in suitable format.

**Answer:**

### (a) Operations in Dictionary

**1. Traversing** — Iterating over the keys (and their associated values) using a `for` loop.
```python
d = {1: 'a', 2: 'b', 3: 'c'}
for key in d:
    print(key, d[key])
```

**2. Membership** — Testing whether a key exists, using `in` / `not in`.
```python
print(3 in d)        # True
print(10 not in d)    # True
```

**3. Updating/Adding** — Assigning a value to a key (existing or new).
```python
d[4] = 'd'    # adds a new key-value pair
```

**4. Deleting** — Using `pop()`, `del`, or `clear()` as discussed earlier.

### (b) Program: Dictionary of Squares (1 to n)
```python
# Program to generate a dictionary of (i : i*i) pairs for i from 1 to n
n = int(input("Enter the value of n: "))
square_dict = {}

for i in range(1, n + 1):
    square_dict[i] = i * i

print("Dictionary of squares:")
for key, value in square_dict.items():
    print(key, ":", value)
```

**Sample Output (n = 4)**
```
Dictionary of squares:
1 : 1
2 : 4
3 : 9
4 : 16
```

### Explanation
The `for` loop iterates from 1 to `n`, and for every value of `i`, the key-value pair `i : i*i` is inserted into `square_dict`. Finally, `dict.items()` is used to neatly print each key alongside its corresponding square value.

---

## Question 12
**Question:** Develop a Python program to define a class called Circle that takes the radius as its parameter and a method to compute its perimeter.

**Answer:**

```python
import math

# Program defining a class Circle with a method to compute perimeter (circumference)
class Circle:
    def __init__(self, radius):
        self.radius = radius      # instance variable for radius

    def perimeter(self):
        return 2 * math.pi * self.radius

# Creating an object of class Circle
c1 = Circle(7)
print("Perimeter (circumference) of circle:", c1.perimeter())
```

**Output**
```
Perimeter (circumference) of circle: 43.982297150257104
```

### Explanation
The `__init__()` constructor initializes the instance variable `radius` when a `Circle` object is created. The `perimeter()` method applies the formula for the circumference of a circle, `2 × π × radius`, using the accurate value of `π` from Python's `math` module, and returns the result to the caller.

---

## Question 13
**Question:** (a) What is Object-oriented programming? Explain Data Encapsulation in OOP. (b) What is a class? How to define a class in python?

**Answer:**

### (a) Object-Oriented Programming and Data Encapsulation

**Object-Oriented Programming (OOP)**
OOP is a programming paradigm that organizes software design around **objects** (instances of classes) rather than functions and logic alone. It models real-world entities as objects containing both data (attributes) and behaviour (methods), allowing a problem to be represented in terms of interacting objects.

**Data Encapsulation**
Encapsulation is the OOP principle of **bundling data (attributes) and the methods that operate on that data within a single unit (a class)**, while restricting direct access to some of the object's internal components from outside the object. This restriction prevents accidental modification of data and is typically implemented by providing controlled access through special methods known as **getters** and **setters**. Encapsulation is closely related to (and often used synonymously with) the concept of **data hiding/abstraction**.
```python
class Account:
    def __init__(self, balance):
        self.__balance = balance      # "private" attribute (name-mangled)

    def get_balance(self):             # getter
        return self.__balance

    def deposit(self, amount):          # setter-like method
        if amount > 0:
            self.__balance += amount

acc = Account(1000)
acc.deposit(500)
print(acc.get_balance())     # 1500
```

### (b) Class and Class Definition

**What is a Class?**
A class is a **blueprint or template** from which objects are created; it is a user-defined data type that groups together data members (attributes) and method members (functions) that describe the structure and behaviour common to all its objects.

**Defining a Class in Python**
```python
class class_name:
    'optional docstring'
    # data members and method members (class_suite)
```
**Example**
```python
class Student:
    'Student details'
    def fill_details(self, name, branch):
        self.name = name
        self.branch = branch

    def print_details(self):
        print("Name:", self.name, "Branch:", self.branch)
```

### Conclusion
OOP centers program design around classes and objects; encapsulation, one of its core pillars, protects an object's internal state by exposing only controlled access through methods, which is precisely what the `class` keyword and its method definitions enable in Python.

---

## Question 14
**Question:** With an example program explain how Objects are mutable.

**Answer:**

### Concept: Objects are Mutable
"Objects are mutable" means that the internal state (attribute values) of an object can be changed at any point after its creation, simply by reassigning new values to its attributes — without needing to create a new object.

### Example Program
```python
class Student:
    def fill_details(self, name, branch, year):
        self.name = name
        self.branch = branch
        self.year = year

    def print_details(self):
        print("Name:", self.name)
        print("Branch:", self.branch)
        print("Year:", self.year)

# Create an object and fill initial details
s1 = Student()
s1.fill_details("John", "ECE", 2023)
print("Before modification:")
s1.print_details()

# Modify the state of the SAME object
s1.branch = "CSE"          # directly changing an attribute
print("\nAfter modification:")
s1.print_details()
```

**Output**
```
Before modification:
Name: John
Branch: ECE
Year: 2023

After modification:
Name: John
Branch: CSE
Year: 2023
```

### Explanation
The object `s1` is created only once. Its `branch` attribute is later changed from `"ECE"` to `"CSE"` by directly reassigning the attribute — the object's identity (`s1`) remains the same, but its internal state has changed. This demonstrates mutability: unlike immutable types (strings, tuples), an object's attributes can be altered in place throughout its lifetime.

---

## Question 15
**Question:** Define an object. Develop a Python program to explain the concept of class and objects.

**Answer:**

### Definition of an Object
An **object** is an instance of a class; it is a concrete entity created according to the blueprint provided by the class, possessing its own copy of the class's attributes and access to its methods. While a class defines the structure and behaviour common to a group of entities, an object represents one specific occurrence with actual data values. The process of creating an object from a class is called **instantiation**.

### Python Program
```python
# Program illustrating the concept of class and objects

class Fruit:
    def __init__(self, name, color, taste):
        self.name = name          # data member (attribute)
        self.color = color
        self.taste = taste

    def describe(self):            # method member
        print(self.name, "is", self.color, "and tastes", self.taste)

# Creating multiple objects (instances) of the class Fruit
apple = Fruit("Apple", "red", "sweet")
lemon = Fruit("Lemon", "yellow", "sour")

# Accessing methods through the objects
apple.describe()
lemon.describe()
```

**Output**
```
Apple is red and tastes sweet
Lemon is yellow and tastes sour
```

### Explanation
Here, `Fruit` is the **class** — a general template specifying that every fruit object will have a `name`, `color` and `taste`, along with a `describe()` method. `apple` and `lemon` are two separate **objects** (instances) of this same class, each holding its own distinct attribute values. Calling `describe()` on each object operates on that object's own data, illustrating how a single class definition can be used to create and manage multiple independent objects.

### Conclusion
The class-object relationship is fundamental to OOP: the class is defined once, while any number of objects, each with their own state, can be instantiated from it — enabling reusable, organized and modular representation of real-world entities in code.

---
