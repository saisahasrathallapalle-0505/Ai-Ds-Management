#include <stdio.h>

int main() {
    char name[50];
    int rollNo;
    float aiMarks, dsMarks, average;

    printf("====================================\n");
    printf("   AI & DS Student Management System\n");
    printf("====================================\n");

    printf("Enter Student Name: ");
    scanf("%s", name);

    printf("Enter Roll Number: ");
    scanf("%d", &rollNo);

    printf("Enter AI Marks: ");
    scanf("%f", &aiMarks);

    printf("Enter Data Science Marks: ");
    scanf("%f", &dsMarks);

    average = (aiMarks + dsMarks) / 2;

    printf("\n========== STUDENT REPORT ==========\n");
    printf("Student Name : %s\n", name);
    printf("Roll Number  : %d\n", rollNo);
    printf("AI Marks     : %.2f\n", aiMarks);
    printf("DS Marks     : %.2f\n", dsMarks);
    printf("Average      : %.2f\n", average);

    if (average >= 90)
        printf("Grade        : A+\n");
    else if (average >= 75)
        printf("Grade        : A\n");
    else if (average >= 60)
        printf("Grade        : B\n");
    else if (average >= 40)
        printf("Grade        : C\n");
    else
        printf("Grade        : Fail\n");

    printf("\nThank You for Using AI & DS Student Management System.\n");

    return 0;
}
