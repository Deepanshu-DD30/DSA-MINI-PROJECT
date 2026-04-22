# DSA-MINI-PROJECT
#include <stdio.h>

int main() {
    int marks[100], n, i;
    int sum = 0, highest, lowest, search, found = 0;

    // Input number of students
    printf("Enter number of students: ");
    scanf("%d", &n);

    // Input marks
    printf("Enter marks:\n");
    for(i = 0; i < n; i++) {
        scanf("%d", &marks[i]);
        sum += marks[i];
    }

    // Calculate average
    float average = (float)sum / n;

    // Find highest and lowest
    highest = lowest = marks[0];
    for(i = 1; i < n; i++) {
        if(marks[i] > highest)
            highest = marks[i];
        if(marks[i] < lowest)
            lowest = marks[i];
    }

    // Search marks
    printf("Enter marks to search: ");
    scanf("%d", &search);

    for(i = 0; i < n; i++) {
        if(marks[i] == search) {
            printf("Marks found at position %d\n", i + 1);
            found = 1;
            break;
        }
    }

    if(!found) {
        printf("Marks not found\n");
    }

    // Sorting (Bubble Sort)
    for(i = 0; i < n - 1; i++) {
        for(int j = 0; j < n - i - 1; j++) {
            if(marks[j] > marks[j + 1]) {
                int temp = marks[j];
                marks[j] = marks[j + 1];
                marks[j + 1] = temp;
            }
        }
    }

    // Display results
    printf("\n--- Analysis ---\n");
    printf("Average Marks = %.2f\n", average);
    printf("Highest Marks = %d\n", highest);
    printf("Lowest Marks = %d\n", lowest);

    printf("Sorted Marks:\n");
    for(i = 0; i < n; i++) {
        printf("%d ", marks[i]);
    }

    return 0;
}
