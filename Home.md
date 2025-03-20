no 6 factors of a number
#include <stdio.h>

int main() {
    int num;

    printf("Enter a number: ");
    scanf("%d", &num);

    printf("Factors of %d are: ", num);
    for (int i = 1; i <= num; i++) {
        if (num % i == 0) {
            printf("%d ", i); 
        }
    }

    return 0;
}



no. 7  multiplication table

#include <stdio.h>

int main() {
    int num;

    // Step 2: Read the number from the user
    printf("Enter a number: ");
    scanf("%d", &num);

    // Step 3: Generate and print the multiplication table
    printf("Multiplication Table of %d:\n", num);
    for (int i = 1; i <= 10; i++) {
        printf("%d x %d = %d\n", num, i, num * i);
    }

    return 0;
}


no. 8  lcm of 2 no

#include <stdio.h>
int main() {
    int a, b, lcm;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    lcm = (a > b) ? a : b;

    while (1) {
        if (lcm % a == 0 && lcm % b == 0) {
            printf("LCM of %d and %d is %d\n", a, b, lcm);
            break;
        }
        lcm++; 
    }
    return 0;
}

no 9 Find sum of odd and even digits of a number\

#include <stdio.h>

int main() {
    int n, digit, sumOdd = 0, sumEven = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    while (n > 0) {
        digit = n % 10;  
        if (digit % 2 == 0)
            sumEven += digit;  
        else
            sumOdd += digit;  
        n /= 10;  
    }

    printf("Even Sum: %d\n", sumEven);
    printf("Odd Sum: %d\n", sumOdd);

    return 0;
}

no 10 Find sum of digits of a number

#include <stdio.h>

int main() {
    int n, digit, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);


    while (n > 0) {
        digit = n % 10;  
        sum += digit;    
        n /= 10;         
    }

    printf("Sum of digits: %d\n", sum);

    return 0;
}
no 11 Factorial

#include <stdio.h>

int main() {
    int n, i;
    unsigned long long factorial = 1;

    // Read the number
    printf("Enter a positive integer: ");
    scanf("%d", &n);

    // Check if the number is negative
    if (n < 0)
        printf("Factorial of a negative number doesn't exist.\n");
    else {
        for (i = 1; i <= n; i++) {
            factorial *= i;  // Multiply factorial by current number
        }
        printf("Factorial of %d = %llu\n", n, factorial);
    }

    return 0;
}
