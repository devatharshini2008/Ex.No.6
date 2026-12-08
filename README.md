# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 8/12/26
# Register no. 212225060047
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.
# Conclusion:
# Python Program:
~~~
def factorial(n):
    if n < 0:
        return "Invalid input"
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

num = int(input("Enter a number: "))
print("Factorial:", factorial(num))
~~~
# C Program
~~~
#include <stdio.h>

int main() {
    int n, i;
    unsigned long long fact = 1;

    printf("Enter a number: ");
    scanf("%d", &n);

    if (n < 0) {
        printf("Invalid input");
    } else {
        for (i = 1; i <= n; i++) {
            fact *= i;
        }
        printf("Factorial: %llu", fact);
    }

    return 0;
}
~~~
# Java Program
~~~
import java.util.Scanner;

public class Factorial {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a number: ");
        int n = sc.nextInt();

        long fact = 1;

        if (n < 0) {
            System.out.println("Invalid input");
        } else {
            for (int i = 1; i <= n; i++) {
                fact *= i;
            }
            System.out.println("Factorial: " + fact);
        }

        sc.close();
    }
}
~~~
# Output:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/1aa4146d-2ee6-4029-a735-5ec080c9c164" />

## Positive input

This smartphone offers outstanding battery life and an intelligent AI camera that captures stunning photos.

## Generated Review:

This smartphone offers outstanding battery life and an intelligent AI camera that captures stunning photos.

Sentiment Analysis: {'neg': 0.0, 'neu': 0.556, 'pos': 0.444, 'compound': 0.8625}

Insight: The review is positive and suitable for marketing promotion.

## Negative input

This smartphone offers bad battery life condition and not an intelligent AI camera that captures photos.

## Generated Review:

This smartphone offers bad battery life condition and not an intelligent AI camera that captures photos.

Sentiment Analysis: {'neg': 0.299, 'neu': 0.701, 'pos': 0.0, 'compound': -0.7167}

Insight: The review tone is neutral or negative.

# Result: 
The corresponding Prompt is executed successfully.
