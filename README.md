## 10. Implementation of programs using pointer arithmetic.
# Ex.No:21
  Implement a C program to demonstrate call by value and call by reference by swapping two integers using separate functions.
# Date : 
# Date :2/12/2026
# Aim:
 To implement a C program that illustrates the difference between call by value and call by reference by swapping two integer variables using two separate functions.
# Algorithm:
@@ -39,7 +39,62 @@
### Step 12: 
  Stop
# Program:
```
#include <stdio.h>

// Step 3: Function prototypes
void swapv(int x, int y);   // Call by value
void swapr(int *x, int *y); // Call by reference

int main()
{
    int a = 10, b = 20;

    // Step 5: Before swap by value
    printf("Before swapv(): a = %d, b = %d\n", a, b);

    // Step 6: Swap using call by value
    swapv(a, b);

    // After swap by value
    printf("After swapv(): a = %d, b = %d (unchanged)\n", a, b);

    // Step 7: Before swap by reference
    printf("Before swapr(): a = %d, b = %d\n", a, b);

    // Step 8: Swap using call by reference
    swapr(&a, &b);

    // After swap by reference
    printf("After swapr(): a = %d, b = %d (swapped)\n", a, b);

    return 0;
}

// Step 10: Swap using call by value
void swapv(int x, int y)
{
    int temp;
    temp = x;
    x = y;
    y = temp;
    printf("Inside swapv(): x = %d, y = %d (swapped inside function)\n", x, y);
}

// Step 11: Swap using call by reference
void swapr(int *x, int *y)
{
    int temp;
    temp = *x;
    *x = *y;
    *y = temp;
    printf("Inside swapr(): *x = %d, *y = %d (swapped inside function)\n", *x, *y);
}

```
# Output:
<img width="639" height="385" alt="image" src="https://github.com/user-attachments/assets/95ad8bcd-964a-40c9-a40c-17682e7fbb5b" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.

@@ -48,7 +103,7 @@
# IAPR-5- Module 5 - FoC
# Ex.No:22
  Implement a C program to generate the Fibonacci series using a recursive function. The program should accept a positive integer n and display the first n terms of the Fibonacci sequence.
# Date : 
# Date : 2/12/2026 
# Aim:
  To implement a C program that uses a recursive function to generate and display the Fibonacci series for a given number of terms.
# Algorithm:
@@ -77,7 +132,45 @@
### Step 10:
  Stop
# Program:
```
#include <stdio.h>

// Step 3: Recursive function to find Fibonacci number at position x
int fibo(int x)
{
    if (x == 0)
        return 0;
    else if (x == 1)
        return 1;
    else
        return fibo(x - 1) + fibo(x - 2);
}

int main()
{
    int n, i;

    // Step 5: Prompt the user
    printf("Enter the number of terms in Fibonacci series: ");
    scanf("%d", &n);

    // Step 7: Display message
    printf("Fibonacci series of %d terms:\n", n);

    // Step 8: Generate and print Fibonacci series
    for (i = 0; i < n; i++)
    {
        printf("%d ", fibo(i));
    }
    printf("\n");

    return 0;
}

```
# Output:
<img width="548" height="349" alt="image" src="https://github.com/user-attachments/assets/f41b2e73-1234-4e62-8e28-4074c737427e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

@@ -86,7 +179,7 @@ Thus, the program was implemented and executed successfully, and the required ou
# IAPR-5- Module 5 - FoC
# Ex.No:23
   Implement a C program to demonstrate recursion by printing a sequence of even or odd numbers from a given lower limit to an upper limit, with each recursive call progressing by 2.
# Date : 
# Date : 2/12/2026
# Aim:
  To implement a C program that uses a recursive function to print even or odd numbers in a specified range based on the starting value provided by the user.
# Algorithm:
@@ -119,7 +212,53 @@ Thus, the program was implemented and executed successfully, and the required ou
### Step 12:
  Stop
# Program:
```
#include <stdio.h>

// Step 3: Recursive function to print numbers with a step of 2
void printEvenOdd(int cur, int limit)
{
    if (cur > limit) // Step 11.1: Terminate recursion
        return;

    if (cur == limit) // Step 11.2: Last number, no trailing comma
        printf("%d", cur);
    else // Step 11.3: Print current number with comma
        printf("%d, ", cur);

    // Step 11.4: Recursive call
    printEvenOdd(cur + 2, limit);
}

int main()
{
    int lowerLimit, upperLimit;

    // Step 5: Prompt user for lower limit
    printf("Enter the lower limit: ");
    scanf("%d", &lowerLimit);

    // Step 7: Prompt user for upper limit
    printf("Enter the upper limit: ");
    scanf("%d", &upperLimit);

    // Step 9: Display message
    if (lowerLimit % 2 == 0)
        printf("Even numbers in the range %d to %d:\n", lowerLimit, upperLimit);
    else
        printf("Odd numbers in the range %d to %d:\n", lowerLimit, upperLimit);

    // Step 10: Call the recursive function
    printEvenOdd(lowerLimit, upperLimit);

    printf("\n");
    return 0;
}

```
# Output:
<img width="446" height="359" alt="image" src="https://github.com/user-attachments/assets/aba02c33-89f6-4026-81b9-3d73e0f8f766" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

@@ -128,7 +267,7 @@ Thus, the program was implemented and executed successfully, and the required ou
# IAPR-5- Module 5 - FoC
# Ex.No:24
   Implement a C program that dynamically allocates memory using calloc(), accepts integer inputs from the user, computes their sum, and prints the sum.
# Date : 
# Date : 2/12/2026
# Aim:
  To implement a C program that dynamically allocates memory for an array of integers using calloc(), accepts elements from the user, computes their sum, and displays the sum.
# Algorithm:
@@ -161,7 +300,55 @@ Thus, the program was implemented and executed successfully, and the required ou
### Step 11:
  Stop
# Program:
```
#include <stdio.h>
#include <stdlib.h>  // Required for calloc() and free()

int main()
{
    int *ptr;       // Step 3a: Pointer to int
    int n, i, sum = 0;

    // Step 4: Read number of integers
    printf("Enter the number of integers: ");
    scanf("%d", &n);

    // Step 5: Allocate memory using calloc
    ptr = (int *)calloc(n, sizeof(int));

    // Step 6: Check if memory allocation was successful
    if (ptr == NULL)
    {
        printf("Memory allocation failed!\n");
        return 1; // Exit program
    }

    // Step 7: Read n integers from the user
    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++)
    {
        scanf("%d", ptr + i);  // Store input at ptr + i
    }

    // Step 8: Compute sum of the elements
    for (i = 0; i < n; i++)
    {
        sum += *(ptr + i); // Access value at ptr + i
    }

    // Step 9: Print the sum
    printf("Sum of the entered integers: %d\n", sum);

    // Step 10: Free the allocated memory
    free(ptr);

    return 0;
}

```
# Output:
<img width="530" height="405" alt="image" src="https://github.com/user-attachments/assets/a24e815d-0e73-434f-9b21-8a13d4c622d3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

@@ -170,7 +357,7 @@ Thus, the program was implemented and executed successfully, and the required ou
# IAPR-5- Module 5 - FoC
# Ex.No:25
   Implement a C program that reads a set of integers into an array and displays the array elements using a user-defined function.
# Date : 
# Date : 2/12/2026
# Aim:
  To implement a C program that reads integers into an array and displays the elements using a user-defined function.
# Algorithm:
@@ -197,6 +384,47 @@ Thus, the program was implemented and executed successfully, and the required ou
### Step 10:
  Stop
# Program:
```
#include <stdio.h>

// Step 3: Function prototype
void displayArray(int *arr, int size);

int main()
{
    int arr[5];   // Step 4: Declare array of size 5
    int i;

    // Step 5: Prompt user
    printf("Enter 5 integers:\n");

    // Step 6: Read integers into the array
    for (i = 0; i < 5; i++)
    {
        scanf("%d", &arr[i]);
    }

    // Step 7: Call function to display array elements
    displayArray(arr, 5);

    return 0;
}

// Step 8: Function definition
void displayArray(int *arr, int size)
{
    int i;
    printf("The elements of the array are:\n");
    for (i = 0; i < size; i++)
    {
        printf("%d ", *(arr + i));  // Using pointer arithmetic
    }
    printf("\n");
}

```
# Output:
<img width="393" height="288" alt="image" src="https://github.com/user-attachments/assets/9c0283e0-1a82-484a-a69c-de7898a87f1b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
