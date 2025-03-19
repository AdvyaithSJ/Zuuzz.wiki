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


no. 8  