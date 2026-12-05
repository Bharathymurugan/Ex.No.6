# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 05.12.2026
# Register no: 212225040046

# EXPERIMENT 6: AI-ASSISTED PROGRAMMING AND DEBUGGING 

## 1. AIM 

To explore the use of Generative AI tools in programming and debugging by generating programs in Python, C and Java, identifying and correcting errors, optimizing code, analysing computational complexity and generating unit tests. 

## 2. OBJECTIVES 

To understand how AI tools assist in writing programs using different programming languages. 

To learn how to design effective prompts for code generation. 

To identify and debug errors in AI-generated programs. 

To improve code efficiency through optimization techniques. 

To understand time and space complexity of programs. 

To generate unit test cases using AI tools. 

To compare manual programming with AI-assisted programming based on code quality, accuracy, efficiency and readability. 

## 3. AI TOOLS AND SOFTWARE REQUIRED 

AI Tool: 

ChatGPT / Google Gemini 

Programming Languages: 

Python 

C 

Java 

Software Requirements: 

Visual Studio Code 

Python interpreter 

GCC compiler 

Java Development Kit (JDK) 

## 4. PROJECT TITLE 

IoT-Based Temperature Monitoring System 

## 5. PROBLEM STATEMENT 

Temperature monitoring is an important requirement in several engineering applications, including industrial automation, environmental monitoring and IoT-based systems. 

In a temperature monitoring system, sensor readings are collected periodically and analysed to identify abnormal temperature conditions. Manually analysing multiple readings can be inefficient and may result in delayed identification of critical temperature changes. 

The proposed solution is a simple temperature monitoring program that accepts multiple temperature readings, calculates the average, identifies the minimum and maximum temperatures, and generates an alert when the temperature exceeds a predefined threshold. 

The same problem is implemented using Python, C and Java with the assistance of Generative AI. The generated programs are then analysed, debugged, optimized and tested. 

## 6. INTRODUCTION 

AI-assisted programming involves using Artificial Intelligence tools to support software development activities such as code generation, debugging, optimization, documentation and testing. 

By providing clear instructions through prompts, developers can obtain code suggestions, identify potential programming errors and understand the implementation of different algorithms. 

In this experiment, an IoT-based Temperature Monitoring System is selected as the engineering problem. Generative AI is used to develop the same functionality in Python, C and Java. 

The generated programs are further examined for correctness, efficiency, readability and maintainability. 

## 7. FUNCTIONAL REQUIREMENTS 

The temperature monitoring program should perform the following operations: 

Accept multiple temperature readings from the user. 

Store the collected readings. 

Calculate the average temperature. 

Identify the minimum temperature. 

Identify the maximum temperature. 

Compare the readings against a predefined threshold. 

Display an alert if any reading exceeds the threshold. 

Display the final temperature analysis. 

Assumptions: 

Temperature readings are provided manually as simulated sensor inputs. 

The threshold temperature is predefined as 40°C. 

At least one temperature reading must be provided. 

The program does not require an actual physical temperature sensor. 

## 8. PROCEDURE 

Select an engineering problem suitable for implementation using multiple programming languages. 

Define the functional requirements and expected program output. 

Prepare prompts to generate the required programs using an AI tool. 

Generate the Python, C and Java implementations. 

Examine the generated source code for syntax errors, logical errors and incorrect assumptions. 

Use AI-assisted debugging to identify and correct potential errors. 

Optimize the generated programs to improve code efficiency and readability. 

Analyse the time and space complexity of each implementation. 

Generate unit test cases to verify the correctness of the programs. 

Execute the programs and record the actual outputs. 

Compare manual coding and AI-assisted coding based on code quality, correctness, efficiency and readability. 

## 9. IMPLEMENTATION USING AI-ASSISTED PROGRAMMING 

### Stage 1: Python Code Generation 

Objective: Generate a Python program for the temperature monitoring system. 

Prompt: 

I am developing an IoT-based Temperature Monitoring System as an engineering mini project. 

Write a Python program that accepts multiple temperature readings from the user and performs the following operations: 

Calculate the average temperature. 

Find the minimum and maximum temperature. 

Check whether any temperature reading exceeds 40°C. 

Display an appropriate warning if the threshold is exceeded. 

Display all the calculated results clearly. 

Use simple Python concepts and write clean, readable and modular code. Include input validation to handle invalid inputs. Explain how the program works. 

Expected Output: A Python program that performs temperature analysis and generates alerts based on the predefined threshold. 

### Stage 2: C Programming Code Generation 

Objective: Generate the same functionality using the C programming language. 

Prompt: 

Implement the IoT-based Temperature Monitoring System using the C programming language. 

The program should accept multiple temperature readings and perform the following operations: 

Calculate the average temperature. 

Find the minimum and maximum temperature. 

Check whether any reading exceeds 40°C. 

Display an alert when the threshold is exceeded. 

Display the final analysis. 

Use arrays, loops, conditional statements and appropriate functions wherever necessary. Include input validation and explain the logic behind the implementation. 

Ensure that the program compiles correctly using GCC. 

Expected Output: A C program implementing the same temperature monitoring functionality. 

### Stage 3: Java Code Generation 

Objective: Implement the temperature monitoring system using Java. 

Prompt: 

Develop a Java program for an IoT-based Temperature Monitoring System. 

The program should: 

Accept multiple temperature readings. 

Calculate the average temperature. 

Identify the minimum and maximum readings. 

Check whether any reading exceeds 40°C. 

Display an appropriate alert. 

Print the final temperature analysis. 

Use appropriate Java concepts such as arrays, loops, conditional statements and methods. Include input validation and maintain readable code. 

Explain the program structure and provide the instructions required to compile and execute the program. 

Expected Output: A Java program implementing the same functionality using Java programming concepts. 

### Stage 4: Bug Identification and Debugging 

Objective: Identify possible errors in the generated programs and obtain corrections using AI. 

Prompt: 

Review the following temperature monitoring program and perform a detailed debugging analysis. 

Examine the code for: 

Syntax errors. 

Logical errors. 

Incorrect calculations. 

Input validation issues. 

Boundary condition errors. 

Potential runtime errors. 

Identify each issue, explain why it occurs and provide the corrected code. 

Also explain what changes were made and how they improve the correctness of the program. 

Code: 
```

import java.util.Locale; 

import java.util.Scanner; 

  

public class TemperatureMonitor { 

  

    private static final int MAX_READINGS = 100; 

    private static final double TEMP_THRESHOLD_C = 40.0; 

    private static final double ABSOLUTE_ZERO_C = -273.15; 

  

    private static class TemperatureReport { 

        final int count; 

        final double average; 

        final double minimum; 

        final double maximum; 

        final boolean exceeded; 

        final int breachCount; 

  

        TemperatureReport( 

                int count, 

                double average, 

                double minimum, 

                double maximum, 

                boolean exceeded, 

                int breachCount) { 

            this.count = count; 

            this.average = average; 

            this.minimum = minimum; 

            this.maximum = maximum; 

            this.exceeded = exceeded; 

            this.breachCount = breachCount; 

        } 

    } 

  

    private static int getReadingCount(Scanner scanner, int maxAllowed) { 

        while (true) { 

            System.out.printf(Locale.US, "Enter number of temperature readings (1 to %d): ", maxAllowed); 

            if (!scanner.hasNextLine()) { 

                throw new IllegalStateException("Input stream closed before reading count was provided."); 

            } 

  

            String line = scanner.nextLine().trim(); 

            try { 

                int count = Integer.parseInt(line); 

                if (count >= 1 && count <= maxAllowed) { 

                    return count; 

                } 

                System.out.printf( 

                        Locale.US, 

                        "Invalid input: enter a whole number between 1 and %d.%n", 

                        maxAllowed); 

            } catch (NumberFormatException ex) { 

                System.out.println("Invalid input: enter a valid integer."); 

            } 

        } 

    } 

  

    private static double[] collectTemperatures(Scanner scanner, int count) { 

        if (count <= 0) { 

            throw new IllegalArgumentException("Reading count must be positive."); 

        } 

  

        double[] readings = new double[count]; 

  

        for (int i = 0; i < count; i++) { 

            while (true) { 

                System.out.printf(Locale.US, "Enter reading #%d (°C): ", i + 1); 

                if (!scanner.hasNextLine()) { 

                    throw new IllegalStateException( 

                            "Input stream closed while collecting temperature readings."); 

                } 

  

                String line = scanner.nextLine().trim(); 

                try { 

                    double value = Double.parseDouble(line); 

                    if (Double.isNaN(value) || Double.isInfinite(value)) { 

                        System.out.println("Invalid reading: enter a finite number."); 

                        continue; 

                    } 

                    if (value < ABSOLUTE_ZERO_C) { 

                        System.out.printf( 

                                Locale.US, 

                                "Invalid reading: temperature cannot be below %.2f °C.%n", 

                                ABSOLUTE_ZERO_C); 

                        continue; 

                    } 

  

                    readings[i] = value; 

                    break; 

                } catch (NumberFormatException ex) { 

                    System.out.println("Invalid input: enter a numeric value (for example, 37.5)."); 

                } 

            } 

        } 

  

        return readings; 

    } 

  

    private static TemperatureReport analyzeTemperatures(double[] readings, double threshold) { 

        if (readings == null || readings.length == 0) { 

            throw new IllegalArgumentException("Readings array must not be null or empty."); 

        } 

  

        double sum = readings[0]; 

        double minimum = readings[0]; 

        double maximum = readings[0]; 

        int breachCount = readings[0] > threshold ? 1 : 0; 

  

        for (int i = 1; i < readings.length; i++) { 

            double current = readings[i]; 

            sum += current; 

  

            if (current < minimum) { 

                minimum = current; 

            } 

            if (current > maximum) { 

                maximum = current; 

            } 

            if (current > threshold) { 

                breachCount++; 

            } 

        } 

  

        double average = sum / readings.length; 

        boolean exceeded = breachCount > 0; 

        return new TemperatureReport(readings.length, average, minimum, maximum, exceeded, breachCount); 

    } 

  

    private static void displayReport(double[] readings, TemperatureReport report, double threshold) { 

        System.out.println("\n--- IoT Temperature Monitoring Report ---"); 

        System.out.printf(Locale.US, "Readings Recorded : %d%n", report.count); 

        System.out.printf(Locale.US, "Average Temp      : %.2f °C%n", report.average); 

        System.out.printf(Locale.US, "Minimum Temp      : %.2f °C%n", report.minimum); 

        System.out.printf(Locale.US, "Maximum Temp      : %.2f °C%n", report.maximum); 

        System.out.printf(Locale.US, "Alert Threshold   : %.2f °C%n", threshold); 

  

        if (report.exceeded) { 

            System.out.printf( 

                    Locale.US, 

                    "ALERT             : Temperature exceeded %.1f °C (%d reading(s) above limit).%n", 

                    threshold, 

                    report.breachCount); 

            System.out.print("High Readings     : "); 

            boolean firstPrinted = true; 

            for (int i = 0; i < readings.length; i++) { 

                if (readings[i] > threshold) { 

                    if (!firstPrinted) { 

                        System.out.print(", "); 

                    } 

                    System.out.printf(Locale.US, "#%d (%.2f °C)", i + 1, readings[i]); 

                    firstPrinted = false; 

                } 

            } 

            System.out.println(); 

        } else { 

            System.out.println("Status            : Normal (all readings within safe limit)."); 

        } 

  

        System.out.println("----------------------------------------"); 

    } 

  

    public static void main(String[] args) { 

        System.out.println("IoT Temperature Monitoring System (Java Console Module)"); 

        try (Scanner scanner = new Scanner(System.in)) { 

            int count = getReadingCount(scanner, MAX_READINGS); 

            double[] readings = collectTemperatures(scanner, count); 

            TemperatureReport report = analyzeTemperatures(readings, TEMP_THRESHOLD_C); 

            displayReport(readings, report, TEMP_THRESHOLD_C); 

        } catch (IllegalStateException ex) { 

            System.err.println("Execution stopped: " + ex.getMessage()); 

        } 

    } 

}
```

Expected Output: An analysis of the identified bugs, their causes and the corrected program

### Stage 5: Code Optimization 

Objective: Improve the efficiency, readability and maintainability of the generated programs. 

Prompt: 

Analyse the following temperature monitoring program and suggest improvements to optimize its implementation. 

Consider the following aspects: 

Avoid unnecessary loops and repeated calculations. 

Improve memory usage where applicable. 

Reduce redundant code. 

Improve readability and modularity. 

Use appropriate programming constructs. 

Maintain the original functionality. 

Provide the optimized version of the program and explain the differences between the original and optimized versions. 

Do not introduce unnecessary complexity or change the expected output. 

Expected Output: An optimized program with an explanation of the improvements. 

Model Output: 

Here is an optimization analysis of the hardened Java TemperatureMonitor program from the previous turn, along with a cleaner, leaner version that preserves the exact same behavior and output. 

Optimization Analysis 

Avoid unnecessary loops and repeated calculations: 

analyzeTemperatures already computes average, minimum, maximum, and breach count in a single pass. Avoiding Double.isNaN(value) || Double.isInfinite(value) as a separate if block can be combined cleanly with the range check since Double.parseDouble on finite numbers handles standard values directly (keeping a clean finite check only if needed—actually Double.isNaN(value) || Double.isInfinite(value) is a single fast check, and we don't repeat any loop work). 

In displayReport, printing breach indices can avoid creating extra temporary variables by checking readings[i] > threshold directly in one loop. 

Improve memory usage where applicable: 

Instead of storing exceeded as a separate boolean field inside TemperatureReport when breachCount > 0 already conveys the exact same state, hasBreach() can be a simple helper method (return breachCount > 0;). That removes redundant state in the report object. 

For small sample counts (count up to 100), a plain double[] array is already lightweight and avoids boxing overhead (Double vs. double). 

Reduce redundant code: 

Both getReadingCount and collectTemperatures read a non-empty trimmed line from Scanner and report missing input if hasNextLine() is false. Extracting a small readLine(Scanner scanner, String prompt, String eofMessage) helper removes repeated prompt-and-EOF boilerplate. 

Improve readability and modularity: 

Breaking input reading (readLine) from parsing/validation (getReadingCount, collectTemperatures) keeps each method focused and concise. 

Use appropriate programming constructs: 

record TemperatureReport(int count, double average, double minimum, double maximum, int breachCount) (or a concise private static class) keeps the summary structure clear and idiomatic while keeping compatibility with standard Java compilers. Using a clean private static final class works across all Java versions without requiring newer language features. 

Maintain the original functionality: 

Prompts, validation rules (1 to MAX_READINGS, no values below -273.15°C), 40.0°C threshold check, formatted report, and console output remain identical. 

Optimized Program (TemperatureMonitor.java) 

Java 
```
import java.util.Locale; 
import java.util.Scanner; 
 
public class TemperatureMonitor { 
 
    private static final int MAX_READINGS = 100; 
    private static final double TEMP_THRESHOLD_C = 40.0; 
    private static final double ABSOLUTE_ZERO_C = -273.15; 
 
    private static final class TemperatureReport { 
        final int count; 
        final double average; 
        final double minimum; 
        final double maximum; 
        final int breachCount; 
 
        TemperatureReport( 
                int count, 
                double average, 
                double minimum, 
                double maximum, 
                int breachCount) { 
            this.count = count; 
            this.average = average; 
            this.minimum = minimum; 
            this.maximum = maximum; 
            this.breachCount = breachCount; 
        } 
 
        boolean exceeded() { 
            return breachCount > 0; 
        } 
    } 
 
    private static String readLine(Scanner scanner, String prompt, String eofMessage) { 
        System.out.print(prompt); 
        if (!scanner.hasNextLine()) { 
            throw new IllegalStateException(eofMessage); 
        } 
        return scanner.nextLine().trim(); 
    } 
 
    private static int getReadingCount(Scanner scanner, int maxAllowed) { 
        String prompt = String.format( 
                Locale.US, "Enter number of temperature readings (1 to %d): ", maxAllowed); 
        while (true) { 
            String line = readLine( 
                    scanner, prompt, "Input stream closed before reading count was provided."); 
            try { 
                int count = Integer.parseInt(line); 
                if (count >= 1 && count <= maxAllowed) { 
                    return count; 
                } 
                System.out.printf( 
                        Locale.US, 
                        "Invalid input: enter a whole number between 1 and %d.%n", 
                        maxAllowed); 
            } catch (NumberFormatException ex) { 
                System.out.println("Invalid input: enter a valid integer."); 
            } 
        } 
    } 
 
    private static double[] collectTemperatures(Scanner scanner, int count) { 
        if (count <= 0) { 
            throw new IllegalArgumentException("Reading count must be positive."); 
        } 
 
        double[] readings = new double[count]; 
        for (int i = 0; i < count; i++) { 
            String prompt = String.format(Locale.US, "Enter reading #%d (°C): ", i + 1); 
            while (true) { 
                String line = readLine( 
                        scanner, 
                        prompt, 
                        "Input stream closed while collecting temperature readings."); 
                try { 
                    double value = Double.parseDouble(line); 
                    if (Double.isNaN(value) || Double.isInfinite(value)) { 
                        System.out.println("Invalid reading: enter a finite number."); 
                    } else if (value < ABSOLUTE_ZERO_C) { 
                        System.out.printf( 
                                Locale.US, 
                                "Invalid reading: temperature cannot be below %.2f °C.%n", 
                                ABSOLUTE_ZERO_C); 
                    } else { 
                        readings[i] = value; 
                        break; 
                    } 
                } catch (NumberFormatException ex) { 
                    System.out.println("Invalid input: enter a numeric value (for example, 37.5)."); 
                } 
            } 
        } 
        return readings; 
    } 
 
    private static TemperatureReport analyzeTemperatures(double[] readings, double threshold) { 
        if (readings == null || readings.length == 0) { 
            throw new IllegalArgumentException("Readings array must not be null or empty."); 
        } 
 
        double sum = readings[0]; 
        double minimum = readings[0]; 
        double maximum = readings[0]; 
        int breachCount = readings[0] > threshold ? 1 : 0; 
 
        for (int i = 1; i < readings.length; i++) { 
            double current = readings[i]; 
            sum += current; 
            if (current < minimum) { 
                minimum = current; 
            } 
            if (current > maximum) { 
                maximum = current; 
            } 
            if (current > threshold) { 
                breachCount++; 
            } 
        } 
 
        return new TemperatureReport( 
                readings.length, sum / readings.length, minimum, maximum, breachCount); 
    } 
 
    private static void displayReport(double[] readings, TemperatureReport report, double threshold) { 
        System.out.println("\n--- IoT Temperature Monitoring Report ---"); 
        System.out.printf(Locale.US, "Readings Recorded : %d%n", report.count); 
        System.out.printf(Locale.US, "Average Temp      : %.2f °C%n", report.average); 
        System.out.printf(Locale.US, "Minimum Temp      : %.2f °C%n", report.minimum); 
        System.out.printf(Locale.US, "Maximum Temp      : %.2f °C%n", report.maximum); 
        System.out.printf(Locale.US, "Alert Threshold   : %.2f °C%n", threshold); 
 
        if (report.exceeded()) { 
            System.out.printf( 
                    Locale.US, 
                    "ALERT             : Temperature exceeded %.1f °C (%d reading(s) above limit).%n", 
                    threshold, 
                    report.breachCount); 
            System.out.print("High Readings     : "); 
            boolean firstPrinted = true; 
            for (int i = 0; i < readings.length; i++) { 
                if (readings[i] > threshold) { 
                    if (!firstPrinted) { 
                        System.out.print(", "); 
                    } 
                    System.out.printf(Locale.US, "#%d (%.2f °C)", i + 1, readings[i]); 
                    firstPrinted = false; 
                } 
            } 
            System.out.println(); 
        } else { 
            System.out.println("Status            : Normal (all readings within safe limit)."); 
        } 
 
        System.out.println("----------------------------------------"); 
    } 
 
    public static void main(String[] args) { 
        System.out.println("IoT Temperature Monitoring System (Java Console Module)"); 
        try (Scanner scanner = new Scanner(System.in)) { 
            int count = getReadingCount(scanner, MAX_READINGS); 
            double[] readings = collectTemperatures(scanner, count); 
            TemperatureReport report = analyzeTemperatures(readings, TEMP_THRESHOLD_C); 
            displayReport(readings, report, TEMP_THRESHOLD_C); 
        } catch (IllegalStateException ex) { 
            System.err.println("Execution stopped: " + ex.getMessage()); 
        } 
    } 
}
```

<img width="755" height="533" alt="image" src="https://github.com/user-attachments/assets/2c7be4b6-27c8-49bb-b513-e8146fa6eaa2" />

### Stage 6: Time and Space Complexity Analysis 

Objective: Understand the computational efficiency of the generated programs. 

Prompt: 

Analyse the time and space complexity of the following temperature monitoring program. 

Explain: 

Time complexity of accepting the temperature readings. 

Time complexity of calculating the average. 

Time complexity of finding the minimum and maximum values. 

Time complexity of checking the threshold condition. 

Overall time complexity. 

Auxiliary space complexity. 

Express the complexity using Big-O notation. Explain how the complexity changes when the number of temperature readings increases. 

Expected Output: A detailed time and space complexity analysis using Big-O notation. 

Model Output: 

Here is the time and space complexity analysis for the TemperatureMonitor program, where $n$ is the number of temperature readings collected (1 to MAX_READINGS). 

Complexity Breakdown 

Accepting temperature readings (collectTemperatures): 

Time complexity: $O(n)$ on average, where $n$ is the number of valid readings. 

Each of the $n$ readings requires one valid input iteration taking constant time $O(1)$. Invalid inputs add retry iterations per invalid entry, which remain constant per prompt and do not change the linear growth with $n$. 

Calculating the average (analyzeTemperatures): 

Time complexity: $O(n)$ to sum all readings, followed by $O(1)$ division by $n$. 

In the single analysis loop, sum += current runs for each element, and sum / readings.length executes once at the end. 

Finding the minimum and maximum values (analyzeTemperatures): 

Time complexity: $O(n)$. 

Initialization uses readings[0] in $O(1)$ time, and each subsequent reading from index 1 to n - 1 is compared against minimum and maximum in $O(1)$ time per element. 

Checking the threshold condition (analyzeTemperatures and displayReport): 

Time complexity: $O(n)$. 

In analyzeTemperatures, checking current > threshold and incrementing breachCount runs once per reading ($O(n)$). If a breach occurs, displayReport scans the readings array once more ($O(n)$) to print each reading above 40.0°C. Two sequential $O(n)$ passes still simplify to $O(n)$. 

Overall time complexity: 

Time complexity: $O(n)$. 

Every stage—input collection ($O(n)$), single-pass analysis ($O(n)$), and report output ($O(n)$)—scales linearly with the number of readings $n$. 

Auxiliary space complexity: 

Space complexity: $O(n)$. 

Excluding the input array itself, collectTemperatures allocates a readings array of size $n$ (double[n]), which grows linearly with $n$. Helper variables (sum, minimum, maximum, breachCount, loop indices, and TemperatureReport) use $O(1)$ extra space. (If readings is counted strictly as input space rather than auxiliary space, auxiliary space is $O(1)$.) 

<img width="937" height="537" alt="image" src="https://github.com/user-attachments/assets/c2182c61-f263-4ebf-af89-4af628d9bb39" />

### Stage 7: Unit Test Generation 

Objective: Generate test cases to verify the correctness of the temperature monitoring programs. 

Prompt: 

Generate unit test cases for the following temperature monitoring program. 

Include test scenarios for: 

Normal temperature readings. 

Temperature exceeding the threshold. 

All readings being below the threshold. 

A single temperature reading. 

Negative temperature values. 

Invalid user inputs. 

Boundary temperature of exactly 40°C. 

Multiple identical temperature readings. 

For each test case, provide: 

Test case ID. 

Input values. 

Expected output. 

Purpose of the test. 

Also generate appropriate automated unit tests for the programming language used. Do not assume that the program passes the tests without execution. 

Expected Output: A collection of test cases and automated testing code where applicable.

<img width="492" height="587" alt="image" src="https://github.com/user-attachments/assets/0de08447-7832-4bbf-922e-a960043731b4" />
<img width="490" height="362" alt="image" src="https://github.com/user-attachments/assets/e2df34ab-715d-4d74-8e13-12cd8508526f" />

Automated Java Test Suite (TemperatureMonitorTest.java) 

This self-contained test runner requires only the standard JDK (javac and java—no external test framework needed) and executes all eight scenarios against TemperatureMonitor.main(...) by capturing System.in and System.out. 

 

Java 
```
import java.io.ByteArrayInputStream; 
import java.io.ByteArrayOutputStream; 
import java.io.InputStream; 
import java.io.PrintStream; 
import java.nio.charset.StandardCharsets; 
 
public class TemperatureMonitorTest { 
 
    private static int passed = 0; 
    private static int failed = 0; 
 
    private static String runProgramWithInput(String simulatedInput) { 
        InputStream originalIn = System.in; 
        PrintStream originalOut = System.out; 
 
        ByteArrayInputStream testIn = 
                new ByteArrayInputStream(simulatedInput.getBytes(StandardCharsets.UTF_8)); 
        ByteArrayOutputStream testOut = new ByteArrayOutputStream(); 
 
        try { 
            System.setIn(testIn); 
            System.setOut(new PrintStream(testOut, true, StandardCharsets.UTF_8)); 
            TemperatureMonitor.main(new String[0]); 
        } finally { 
            System.setIn(originalIn); 
            System.setOut(originalOut); 
        } 
 
        return testOut.toString(StandardCharsets.UTF_8).replace("\r\n", "\n"); 
    } 
 
    private static void verifyContains(String testId, String actualOutput, String expectedSubstring) { 
        if (!actualOutput.contains(expectedSubstring)) { 
            throw new AssertionError( 
                    testId + " failed: expected output to contain [" + expectedSubstring + "]"); 
        } 
    } 
 
    private static void verifyNotContains(String testId, String actualOutput, String forbiddenSubstring) { 
        if (actualOutput.contains(forbiddenSubstring)) { 
            throw new AssertionError( 
                    testId + " failed: expected output NOT to contain [" + forbiddenSubstring + "]"); 
        } 
    } 
 
    private static void runTest(String testId, Runnable testLogic) { 
        try { 
            testLogic.run(); 
            passed++; 
            System.out.println("[PASS] " + testId); 
        } catch (Throwable ex) { 
            failed++; 
            System.out.println("[FAIL] " + testId + " -> " + ex.getMessage()); 
        } 
    } 
 
    public static void main(String[] args) { 
        runTest("TC-01_NormalReadings", () -> { 
            String out = runProgramWithInput("3\n25.0\n30.5\n35.5\n"); 
            verifyContains("TC-01", out, "Average Temp      : 30.33 °C"); 
            verifyContains("TC-01", out, "Minimum Temp      : 25.00 °C"); 
            verifyContains("TC-01", out, "Maximum Temp      : 35.50 °C"); 
            verifyContains("TC-01", out, "Status            : Normal (all readings within safe limit)."); 
        }); 
 
        runTest("TC-02_ExceedingThreshold", () -> { 
            String out = runProgramWithInput("4\n38.0\n42.5\n39.0\n45.0\n"); 
            verifyContains("TC-02", out, "Average Temp      : 41.13 °C"); 
            verifyContains("TC-02", out, "Minimum Temp      : 38.00 °C"); 
            verifyContains("TC-02", out, "Maximum Temp      : 45.00 °C"); 
            verifyContains( 
                    "TC-02", 
                    out, 
                    "ALERT             : Temperature exceeded 40.0 °C (2 reading(s) above limit)."); 
            verifyContains("TC-02", out, "High Readings     : #2 (42.50 °C), #4 (45.00 °C)"); 
        }); 
 
        runTest("TC-03_AllBelowThreshold", () -> { 
            String out = runProgramWithInput("3\n15.0\n22.0\n18.5\n"); 
            verifyContains("TC-03", out, "Average Temp      : 18.50 °C"); 
            verifyContains("TC-03", out, "Minimum Temp      : 15.00 °C"); 
            verifyContains("TC-03", out, "Maximum Temp      : 22.00 °C"); 
            verifyContains("TC-03", out, "Status            : Normal (all readings within safe limit)."); 
            verifyNotContains("TC-03", out, "ALERT"); 
        }); 
 
        runTest("TC-04_SingleReading", () -> { 
            String out = runProgramWithInput("1\n36.4\n"); 
            verifyContains("TC-04", out, "Readings Recorded : 1"); 
            verifyContains("TC-04", out, "Average Temp      : 36.40 °C"); 
            verifyContains("TC-04", out, "Minimum Temp      : 36.40 °C"); 
            verifyContains("TC-04", out, "Maximum Temp      : 36.40 °C"); 
        }); 
 
        runTest("TC-05_NegativeTemperatures", () -> { 
            String out = runProgramWithInput("3\n-10.0\n-5.5\n2.5\n"); 
            verifyContains("TC-05", out, "Average Temp      : -4.33 °C"); 
            verifyContains("TC-05", out, "Minimum Temp      : -10.00 °C"); 
            verifyContains("TC-05", out, "Maximum Temp      : 2.50 °C"); 
            verifyContains("TC-05", out, "Status            : Normal (all readings within safe limit)."); 
        }); 
 
        runTest("TC-06_InvalidInputs", () -> { 
            String out = runProgramWithInput("0\n-2\nabc\n2\nxyz\n-300.0\n20.0\n24.0\n"); 
            verifyContains("TC-06", out, "Invalid input: enter a whole number between 1 and 100."); 
            verifyContains("TC-06", out, "Invalid input: enter a valid integer."); 
            verifyContains("TC-06", out, "Invalid input: enter a numeric value (for example, 37.5)."); 
            verifyContains("TC-06", out, "Invalid reading: temperature cannot be below -273.15 °C."); 
            verifyContains("TC-06", out, "Average Temp      : 22.00 °C"); 
        }); 
 
        runTest("TC-07_ExactThresholdBoundary40C", () -> { 
            String out = runProgramWithInput("3\n39.9\n40.0\n40.1\n"); 
            verifyContains("TC-07", out, "Average Temp      : 40.00 °C"); 
            verifyContains( 
                    "TC-07", 
                    out, 
                    "ALERT             : Temperature exceeded 40.0 °C (1 reading(s) above limit)."); 
            verifyContains("TC-07", out, "High Readings     : #3 (40.10 °C)"); 
            verifyNotContains("TC-07", out, "#2 (40.00 °C)"); 
        }); 
 
        runTest("TC-08_IdenticalReadings", () -> { 
            String out = runProgramWithInput("4\n28.5\n28.5\n28.5\n28.5\n"); 
            verifyContains("TC-08", out, "Average Temp      : 28.50 °C"); 
            verifyContains("TC-08", out, "Minimum Temp      : 28.50 °C"); 
            verifyContains("TC-08", out, "Maximum Temp      : 28.50 °C"); 
            verifyContains("TC-08", out, "Status            : Normal (all readings within safe limit)."); 
        }); 
 
        System.out.printf("%nTest Summary: %d passed, %d failed%n", passed, failed); 
        if (failed > 0) { 
            System.exit(1); 
        } 
    } 
} 
```
 

Compiling and Running the Tests 

Place TemperatureMonitor.java and TemperatureMonitorTest.java in the same directory, then execute: 

 
```
Bash 

javac TemperatureMonitor.java TemperatureMonitorTest.java 
java TemperatureMonitorTest 
```
 

Running this command in your terminal will execute all eight test cases and report the actual pass and failure counts. 

### Stage 8: Code Quality Analysis 

Objective: Evaluate the quality of the generated programs and compare the results with manually written programs. 

Prompt: 

Perform a code quality analysis of the temperature monitoring program. 

Evaluate it based on: 

Correctness. 

Readability. 

Code organization. 

Efficiency. 

Error handling. 

Maintainability. 

Testability. 

Identify the strengths and weaknesses of the implementation. 

Provide a code quality score out of 10 for each criterion and justify each score based on the actual code. 

Do not give high scores without technical justification. 

Expected Output: A code quality evaluation with strengths, weaknesses and improvement suggestions. 

Model Output: 

Here is a code quality evaluation of the optimized Java TemperatureMonitor program from the conversation. Each score out of 10 is tied directly to what appears in the implementation, with strengths and weaknesses called out honestly. 

Evaluation by Criterion 

1. Correctness — 8.5 / 10 

Justification: Core statistics (sum / readings.length, minimum/maximum tracking, and breach counting for current > 40.0) are computed accurately over non-null, non-empty inputs, and Locale.US keeps decimal formatting consistent. However, Double.parseDouble(line) accepts valid Java floating-point literals such as "1e2" or "0x1.4p5" (hexadecimal floating-point) that look unusual as plain sensor inputs, and sum uses a single double accumulator without compensated summation over long series. 

Strengths: Strict > threshold check leaves 40.0 °C as a non-breach boundary; -273.15 °C lower bound guard prevents sub-absolute-zero values; explicit null/empty/non-positive checks guard collectTemperatures and analyzeTemperatures. 

Weaknesses: Accepts exotic Double.parseDouble formats (like hex floats); lacks unit-level assertions in the production class itself. 

2. Readability — 8.5 / 10 

Justification: Method names (getReadingCount, collectTemperatures, analyzeTemperatures, displayReport, readLine) and field names (count, average, minimum, maximum, breachCount) clearly state what each piece does. On the other hand, displayReport mixes formatting and output logic across ~35 lines, and collectTemperatures has nested for + while + if/else if/else + try/catch blocks that require scanning carefully to trace every exit path. 

Strengths: Consistent indentation and naming; cohesive constants at the top (MAX_READINGS, TEMP_THRESHOLD_C, ABSOLUTE_ZERO_C); explicit Locale.US on printf and String.format. 

Weaknesses: Deep nesting inside collectTemperatures; repeated System.out.printf(Locale.US, ...) calls inside displayReport. 

3. Code Organization — 8.0 / 10 

Justification: Separating input collection, statistical analysis, and report printing into distinct private static methods—and grouping metrics into TemperatureReport—gives the class a clear top-to-bottom pipeline in main. Still, everything lives inside a single TemperatureMonitor file with package-private/private helpers, and displayReport knows both the readings array and the TemperatureReport summary. 

Strengths: Clear single-responsibility split between gathering input, computing metrics, and formatting output; readLine centralizes hasNextLine() and trim() handling. 

Weaknesses: All logic resides in one class; displayReport takes both double[] readings and TemperatureReport rather than having TemperatureReport carry breach indices or formatting stay isolated. 

4. Efficiency — 8.5 / 10 

Justification: analyzeTemperatures performs a single $O(n)$ pass over readings to compute sum, min, max, and breachCount, and TemperatureReport avoids storing a redundant exceeded boolean field by computing breachCount > 0. Memory allocation is minimal (double[count] primitive array, no boxing). However, displayReport performs a second pass over readings when report.exceeded() is true, and String.format runs on every loop iteration inside collectTemperatures ("Enter reading #%d (°C): "). 

Strengths: Single-pass analysis ($O(n)$ time); primitive double[] avoids autoboxing; no redundant boolean exceeded field in TemperatureReport. 

Weaknesses: Second scan of readings during breach reporting; formatting prompt string inside the per-reading loop instead of once before the loop. 

5. Error Handling — 8.0 / 10 

Justification: Non-integer counts, non-numeric temperatures, NaN/infinite values, out-of-range counts, and temperatures below -273.15 °C are caught and re-prompted cleanly, while closed input streams throw IllegalStateException and are caught in main. However, main catches IllegalStateException and prints to System.err while returning normally with exit code 0 instead of signaling a non-zero error exit status (System.exit(1) or propagating), and invalid API calls throw raw IllegalArgumentException / IllegalStateException without domain context. 

Strengths: Graceful recovery on bad user input without crashing; explicit hasNextLine() guard prevents NoSuchElementException on EOF. 

Weaknesses: Exits with status 0 after IllegalStateException in main; IllegalArgumentException on count <= 0 or empty readings is only documented in code, not Javadoc. 

6. Maintainability — 8.0 / 10 

Justification: Changing MAX_READINGS, TEMP_THRESHOLD_C, or ABSOLUTE_ZERO_C requires editing a single constant at the top of the class, and the helper methods make future additions (such as unit conversion or logging) straightforward. That said, there are no Javadoc comments explaining method contracts or exceptions, and System.out / System.in are hardcoded rather than injected. 

Strengths: Centralized configuration constants; modular helper methods with low coupling. 

Weaknesses: No Javadoc comments on public/private methods or TemperatureReport; hardcoded System.in and System.out make evolving into an automated sensor pipeline require refactoring. 

7. Testability — 6.5 / 10 

Justification: Because getReadingCount, collectTemperatures, analyzeTemperatures, and displayReport are private static and main reads System.in and writes System.out directly, unit tests cannot call individual methods directly without reflection or stdin/stdout redirection. End-to-end tests work via System.setIn and System.setOut (as seen in TemperatureMonitorTest), which is fragile if prompt wording changes. 

Strengths: Pure calculation logic in analyzeTemperatures is isolated from I/O; deterministic behavior with Locale.US. 

Weaknesses: private visibility on helper methods blocks direct unit testing of parsing and analysis; direct System.in / System.out coupling forces stream-redirection tests rather than direct method/stream injection.

<img width="613" height="590" alt="image" src="https://github.com/user-attachments/assets/a07df51b-f384-4462-9f84-755c9c3caf51" />

### 10. COMPARISON OF PROGRAMMING LANGUAGES 

The same engineering problem is implemented using three programming languages. 
<img width="613" height="335" alt="image" src="https://github.com/user-attachments/assets/d0cac961-79e5-4015-88d3-0bca2214d63b" />

The comparison helps understand how different programming languages approach the same engineering problem.

### 11. MANUAL CODING VS AI-ASSISTED CODING 

The following table can be used to compare the two approaches after completing the implementations. 

<img width="700" height="335" alt="image" src="https://github.com/user-attachments/assets/f61c2158-d628-402c-9d73-826073eaaf83" />

### 12. CODE QUALITY EVALUATION 

The generated programs are evaluated using the following criteria.

<img width="556" height="217" alt="image" src="https://github.com/user-attachments/assets/0f937dd3-4bd6-43b3-baaf-85245fbefef7" />

### 13. OBSERVATIONS 

AI tools can generate implementations of the same engineering problem using different programming languages. 

Clear and detailed prompts help produce code that better satisfies the specified requirements. 

AI-assisted debugging helps identify potential syntax, logical and runtime errors. 

Code optimization suggestions can improve readability and reduce redundant operations. 

AI tools can explain computational complexity using Big-O notation. 

Unit test generation helps identify normal, boundary and invalid input scenarios. 

AI-generated programs require independent verification because generated code may contain incorrect assumptions or implementation errors. 

Manual programming provides direct control over implementation, while AI-assisted programming can support development when its outputs are carefully reviewed. 

### 14. RESULT 

The IoT-Based Temperature Monitoring System was developed using Python, C and Java with the assistance of Generative AI tools. 

The generated programs were examined for possible errors, optimization opportunities, time and space complexity, and unit testing requirements. The experiment demonstrated the application of AI-assisted programming and debugging in solving an engineering problem. 

A comparison between manual coding and AI-assisted coding was established based on code quality, correctness, efficiency, readability and maintainability. 

### 15. CONCLUSION 

AI-assisted programming provides useful support throughout the software development process, from code generation to debugging, optimization and testing. 

Through this experiment, the importance of designing effective prompts and critically evaluating AI-generated code was understood. The comparison of Python, C and Java implementations demonstrated how different programming languages can be used to solve the same engineering problem. 

The experiment also highlighted that AI-generated code should not be accepted without verification. Independent execution, debugging and testing remain essential to ensure the reliability and correctness of software. 

### 16. LEARNING OUTCOMES 

Understood the application of Generative AI in programming. 

Learned to generate code using Python, C and Java through effective prompts. 

Gained knowledge of AI-assisted debugging and code optimization. 

Understood time and space complexity analysis. 

Learned to generate unit test cases for software validation. 

Explored the differences between manual and AI-assisted programming. 

Recognized the importance of human verification in AI-assisted software development.
