# EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER

## Aim:
To write a C program print the lowercase English word corresponding to the number


## Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the program.
 
## Program:
```
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    switch (n) {
        case 1:
            printf("one\n");
            break;
        case 2:
            printf("two\n");
            break;
        case 3:
            printf("three\n");
            break;
        case 4:
            printf("four\n");
            break;
        case 5:
            printf("five\n");
            break;
        case 6:
            printf("six\n");
            break;
        case 7:
            printf("seven\n");
            break;
        case 8:
            printf("eight\n");
            break;
        case 9:
            printf("nine\n");
            break;
        default:
            printf("Greater than 9\n");
            break;
    }

    return 0;
}

```
## Output:

<img width="167" height="126" alt="image" src="https://github.com/user-attachments/assets/e92c29ac-d24d-49ae-bf97-c555ce01fb0c" />


## Result:
Thus, the program is verified successfully
 

# EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .


## Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.


## Algorithm:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
## Program:
```
#include <stdio.h>
#include <string.h>

int main() {
    char s[1000];
    int freq[10] = {0}; 
    
    if (scanf("%999s", s) != 1) {
        return 1;
    }

    
    for (int i = 0; s[i] != '\0'; i++) {
        
        if (s[i] >= '0' && s[i] <= '9') {
            freq[s[i] - '0']++; 
        }
    }

    
    for (int i = 0; i < 10; i++) {
        printf("%d", freq[i]);
        if (i < 9) {
            printf(" "); 
        }
    }
    printf("\n");

    return 0;
}

```

## Output:

<img width="339" height="182" alt="image" src="https://github.com/user-attachments/assets/6fd4d66e-2909-4dcc-8dfc-68b3bd6b5370" />

## Result:
Thus, the program is verified successfully

# EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.


## Aim:
To write a C program to print all of its permutations in strict lexicographical order.

## Algorithm:
1.	Start
2.	Declare variables s (pointer to an array of strings) and n (number of strings)

3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings
4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s
5.	Permutation Generation Loop
6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s
7.	End
 
## Program:
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Helper function to generate the next permutation in lexicographical order
int next_permutation(int n, char **s) {
    int i = n - 1;
    while (i > 0 && strcmp(s[i - 1], s[i]) >= 0) {
        i--;
    }
    if (i <= 0) {
        return 0; // All permutations have been generated
    }

    int j = n - 1;
    while (strcmp(s[i - 1], s[j]) >= 0) {
        j--;
    }

    // Swap s[i - 1] and s[j]
    char *temp = s[i - 1];
    s[i - 1] = s[j];
    s[j] = temp;

    // Reverse the suffix starting at index i
    j = n - 1;
    while (i < j) {
        temp = s[i];
        s[i] = s[j];
        s[j] = temp;
        i++;
        j--;
    }

    return 1;
}

int main() {
    char **s;
    int n;

    // Read number of strings
    scanf("%d", &n);

    // Dynamically allocate memory for array of string pointers
    s = calloc(n, sizeof(char *));
    for (int i = 0; i < n; i++) {
        s[i] = calloc(11, sizeof(char));
        scanf("%s", s[i]);
    }

    do {
        for (int i = 0; i < n; i++) {
            printf("%s%c", s[i], i == n - 1 ? '\n' : ' ');
        }
    } while (next_permutation(n, s));

    
    for (int i = 0; i < n; i++) {
        free(s[i]);
    }
    free(s);

    return 0;
}
```
## Output:

<img width="245" height="291" alt="image" src="https://github.com/user-attachments/assets/8b61115d-6182-4971-9bde-e7b00ea34621" />


## Result:
Thus, the program is verified successfully
 
# EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS
SHOWN BELOW.

## Aim:
To write a C program to print a pattern of numbers from 1 to n as shown below.

## Algorithm:
1.	Start
2.	Declare integer variables n, i, j, min
3.	Read the value of n from the user
4.	Calculate the length of the side of the square matrix: len = n * 2 - 1
5.	Matrix Generation Loop
6.	Calculate min as the minimum distance to the borders
7.	End
 
## Program:
```
#include <stdio.h>

int main() {
    int n, i, j, min;
    
    printf("Enter the value of n: ");
    scanf("%d", &n);
    
    int len = n * 2 - 1;
    
    for (i = 0; i < len; i++) {
        for (j = 0; j < len; j++) {
            // Find the minimum distance to any of the four borders
            min = i < j ? i : j;
            min = min < len - i - 1 ? min : len - i - 1;
            min = min < len - j - 1 ? min : len - j - 1;
            
            printf("%d ", n - min);
        }
        printf("\n");
    }
    
    return 0;
}
```
## Output:

<img width="379" height="479" alt="image" src="https://github.com/user-attachments/assets/ebd1001f-fa30-4b99-934e-aae1900c88ce" />


## Result:
Thus, the program is verified successfully

# EXP NO:10 C PROGRAM TO FIND A SQUARE  OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

## Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

## Algorithm:

1.	Start.
2.	Define a function square() with no parameters. This function will return an integer value.
3.	Inside the function:
o	Declare an integer variable to store the number.
o	Ask the user to input a number.
o	Calculate the square of the number (multiply the number by itself).
o	Return the squared value.
4.	In the main function:
o	Call the square() function and display the result.
5.	End.

## Program:
```
#include <stdio.h>

// Function declaration
int square();

int main() {
    int result;
    result = square();
    
    printf("The square of the number is: %d\n", result);
    
    return 0;
}
int square() {
    int num;
    
    printf("Enter a number: ");
    scanf("%d", &num);
    
    return num * num;
}
```
## Output:
<img width="427" height="172" alt="image" src="https://github.com/user-attachments/assets/2a7a12f6-3220-4804-9c27-7442d373bc4b" />


## Result:
Thus, the program is verified successfully



























