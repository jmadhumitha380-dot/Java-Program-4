# Java-Program-4
Practice program
import java.util.Scanner;

abstract class Student {

    String name;

    int rollNo;

    int[] marks = new int[3];

    void getDetails(Scanner sc) {

        System.out.print("Enter student name: ");

        name = sc.nextLine();

        System.out.print("Enter roll number: ");

        rollNo = sc.nextInt();

        for (int i = 0; i < marks.length; i++) {

            System.out.print("Enter mark for subject " + (i + 1) + ": ");

            marks[i] = sc.nextInt();

        }

    }

    abstract void displayMarkSheet();

}

class MarkSheet extends Student {

    void displayMarkSheet() {

        int total = 0;

        for (int mark : marks) total += mark;

        double average = total / (double) marks.length;

        System.out.println("\n----- MARK SHEET -----");

        System.out.println("Name: " + name);

        System.out.println("Roll Number: " + rollNo);

        for (int i = 0; i < marks.length; i++) {

            System.out.println("Subject " + (i + 1) + ": " + marks[i]);

        }

        System.out.println("Total: " + total);

        System.out.printf("Average: %.2f%n", average);

        System.out.println("Result: " + (average >= 40 ? "PASS" : "FAIL"));

    }

}

public class AbstractMarkSheet {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        MarkSheet student = new MarkSheet();

        student.getDetails(sc);

        student.displayMarkSheet();

        sc.close();

    }

} 
Output

Enter student name: Madhumitha
Enter roll number: 101
Enter mark for subject 1: 85
Enter mark for subject 2: 90
Enter mark for subject 3: 80

----- MARK SHEET -----
Name: Madhumitha
Roll Number: 101
Subject 1: 85
Subject 2: 90
Subject 3: 80
Total: 255
Average: 85.00
Result: PASS
