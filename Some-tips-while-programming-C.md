

### **Topics**

### **1. Storage Classes**
#### **Overview**
- Storage classes define **scope** (where the variable can be accessed), **lifetime** (how long the variable exists in memory), and **linkage** (whether the variable is shared between files).
- **Use Case**: Understanding storage classes is critical for managing memory efficiently and ensuring proper encapsulation in larger programs.

#### **Types**
- **`auto`**:
  - **Scope**: Local to the block or function where declared.
  - **Lifetime**: Exists only during the block's execution.
  - **Use Case**: Temporary variables that do not need to persist after the block ends.
  - **Example**:
    ```c
    void calculate() {
        auto int result = 0; // Temporary storage
        result += 5; // Value lost after the function exits
    }
    ```
- **`register`**:
  - **Scope**: Local to the block or function where declared.
  - **Lifetime**: Exists only during the block's execution.
  - **Special Behavior**: Hints to the compiler to store the variable in a CPU register for faster access.
  - **Use Case**: Variables used frequently in loops or computations (e.g., counters).
  - **Example**:
    ```c
    register int counter;
    for (counter = 0; counter < 1000; counter++) {
        // Fast access in loop
    }
    ```
- **`static`**:
  - **Scope**: 
    - Local `static`: Retains value across function calls.
    - Global `static`: Restricted to the file it is declared in.
  - **Lifetime**: Exists throughout the program's execution.
  - **Use Case**: 
    - Local `static`: Counters or accumulators.
    - Global `static`: Prevent conflicts in multi-file programs.
  - **Example**:
    ```c
    void counter() {
        static int count = 0;
        count++;
        printf("Count: %d\n", count); // Retains value between calls
    }
    ```
- **`extern`**:
  - **Scope**: Global across files.
  - **Lifetime**: Exists throughout the program's execution.
  - **Linkage**: Enables sharing of variables or functions across files.
  - **Use Case**: Shared configuration or state variables.
  - **Example**:
    ```c
    // In file1.c
    int sharedVar = 10;

    // In file2.c
    extern int sharedVar; // Declare for access
    printf("Shared Variable: %d\n", sharedVar);
    ```

---

### **2. Advanced Data Types**
#### **Typedef**
- **Purpose**: Simplifies type declarations and improves code readability.
- **Use Case**: Abstract platform-specific data types or enhance maintainability.
- **Example**:
  ```c
  typedef unsigned long ulong;
  ulong fileSize = 1024;
  ```
- **Benefits**:
  - **Readability**: Code reflects intent (e.g., `Score` instead of `int`).
  - **Portability**: Change data types in one place for platform compatibility.

#### **Variable-Length Arrays (VLAs)**
- **What**: Arrays where size is determined at runtime.
- **Example**:
  ```c
  void example(int n) {
      int array[n]; // Size determined at runtime
      for (int i = 0; i < n; i++) array[i] = i;
  }
  ```
- **Limitations**:
  - Not resizable after creation.
  - Optional in C11 (`__STDC_NO_VLA__` defined if unsupported).

#### **Flexible Arrays**
- **What**: Used in `struct` for arrays with dynamic sizes.
- **Example**:
  ```c
  struct Flex {
      int size;
      int data[];
  };

  struct Flex *flex = malloc(sizeof(struct Flex) + 10 * sizeof(int));
  flex->size = 10;
  ```

#### **Complex Numbers**
- **What**: C99 feature for mathematical operations with real and imaginary components.
- **Example**:
  ```c
  #include <complex.h>
  double complex z = 1.0 + 2.0*I; // 1 + 2i
  ```

---

### **3. Type Qualifiers**
- **`const`**:
  - Prevents accidental modification of variables.
  - Example:
    ```c
    const int x = 100;
    x = 200; // Error: Cannot modify
    ```
- **`volatile`**:
  - Informs the compiler not to optimize the variable, as it may change unexpectedly (e.g., hardware).
  - Example:
    ```c
    volatile int status;
    while (status == 0) {
        // Compiler cannot optimize away this check
    }
    ```
- **`restrict`**:
  - Optimizes pointer access by ensuring no aliasing.
  - Example:
    ```c
    void process(int *restrict p, int *restrict q) {
        *p = *q + 1; // No aliasing assumed
    }
    ```

---

### **4. Bit Manipulation**
- **Binary Operations**:
  - Logical: `&` (AND), `|` (OR), `^` (XOR).
  - Shift: `<<` (left shift), `>>` (right shift).
  - **Use Case**: Modify and test individual bits.
  - Example:
    ```c
    int flags = 0b1010; // Binary representation
    flags |= 0b0100;    // Set bit
    ```
- **Bitfields**:
  - Pack data in structs for efficient memory use.
  - Example:
    ```c
    struct Flags {
        unsigned int a: 1;
        unsigned int b: 3;
    };
    ```
- **Bitmasks**:
  - Use masks to isolate or toggle specific bits.
  - Example:
    ```c
    int flags = 0x0F;
    int mask = 0x04;
    int result = flags & mask; // Check if specific bit is set
    ```

---

### **5. Advanced Control Flow**
- **`goto`**:
  - Used for error handling or breaking nested loops.
  - Example:
    ```c
    goto cleanup;
    cleanup:
        printf("Error encountered\n");
    ```
- **`setjmp/longjmp`**:
  - Implements error recovery.
  - Example:
    ```c
    #include <setjmp.h>
    jmp_buf buf;
    if (setjmp(buf)) {
        printf("Recovered from error\n");
    } else {
        longjmp(buf, 1);
    }
    ```
- **Comma Operator**:
  - Combines multiple operations.
  - Example:
    ```c
    int x = (a++, b + c);
    ```

---

### **6. Threads and Networking**
#### **Threads**:
- Use POSIX threads for multithreading.
- **Example**:
  ```c
  void *threadFunc(void *arg) {
      printf("Thread running\n");
      return NULL;
  }

  pthread_t thread;
  pthread_create(&thread, NULL, threadFunc, NULL);
  pthread_join(thread, NULL);
  ```
#### **Networking**:
- Implement sockets for client-server communication.
- **Example**:
  ```c
  int sockfd = socket(AF_INET, SOCK_STREAM, 0); // Create socket
  ```

---

### **Memory Management**
- **Stack**:
  - Automatically allocated and managed.
  - Faster but limited in size.
  - Local to functions.
- **Heap**:
  - Dynamically allocated using `malloc`, `free`.
  - Larger but slower.
  - **Example**:
    ```c
    int *ptr = malloc(sizeof(int) * 10);
    free(ptr);
    ```

---