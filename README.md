# java-test-0005-final-24763-kalpana
Final Project Assignment - This repository contains the complete final project code and documentation.

public class NumberPattern {
    public static void main(String[] args) {

  int num = 1;

  for (int i = 1; i <= 5; i++) {      // rows
            for (int j = 1; j <= i; j++) {  // numbers in each row
                System.out.print(num + " ");
                num++;
            }
            System.out.println();
        }
    }
}
