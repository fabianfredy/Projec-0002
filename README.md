# Projec-0002
C program that detect day
#include <stdio.h>

int main() {
    int day;

    printf("=== Day Detector Program ===\n");
    printf("Enter number of days: \n");
    scanf("%d", &day);

    switch(day) {
        case 1:
            printf("Monday\n");
            break;

        case 2:
            printf("Tuesday\n");
            break;

        case 3:
            printf("Wednesday\n");
            break;

        case 4:
            printf("Thursday\n");
            break;

        case 5:
            printf("Friday\n");
            break;

        case 6:
            printf("Saturday\n");
            break;

        case 7:
            printf("Sunday\n");
            break;

        default:
            printf("Invalid number\n");
    }

    return 0;
}
