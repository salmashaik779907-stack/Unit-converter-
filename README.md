# Unit-converter-
A console app that converts between common units of length, weight, and temperature. Technologies: Java (switch statements, methods) Difficulty: Beginner Features: length conversion (km/miles/meters/feet), weight conversion (kg/pounds), temperature conversion (Celsius/Fahrenheit), input validation
import java.util.Scanner;

public class UnitConverter {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        boolean running = true;

        System.out.println("===== Unit Converter =====");

        while (running) {
            printMenu();
            String choice = scanner.nextLine().trim();

            switch (choice) {
                case "1": convertLength(scanner); break;
                case "2": convertWeight(scanner); break;
                case "3": convertTemperature(scanner); break;
                case "4":
                    System.out.println("Goodbye!");
                    running = false;
                    break;
                default:
                    System.out.println("Invalid choice. Try again.");
            }
        }
        scanner.close();
    }

    private static void printMenu() {
        System.out.println("\n1. Length (km <-> miles)");
        System.out.println("2. Weight (kg <-> pounds)");
        System.out.println("3. Temperature (Celsius <-> Fahrenheit)");
        System.out.println("4. Exit");
        System.out.print("Enter your choice: ");
    }

    private static void convertLength(Scanner scanner) {
        System.out.println("1. Kilometers to Miles");
        System.out.println("2. Miles to Kilometers");
        System.out.print("Choose: ");
        String option = scanner.nextLine().trim();
        double value = readDouble(scanner, "Enter value: ");

        if (option.equals("1")) {
            double result = value * 0.621371;
            System.out.printf("%.2f km = %.2f miles%n", value, result);
        } else if (option.equals("2")) {
            double result = value / 0.621371;
            System.out.printf("%.2f miles = %.2f km%n", value, result);
        } else {
            System.out.println("Invalid option.");
        }
    }

    private static void convertWeight(Scanner scanner) {
        System.out.println("1. Kilograms to Pounds");
        System.out.println("2. Pounds to Kilograms");
        System.out.print("Choose: ");
        String option = scanner.nextLine().trim();
        double value = readDouble(scanner, "Enter value: ");

        if (option.equals("1")) {
            double result = value * 2.20462;
            System.out.printf("%.2f kg = %.2f lbs%n", value, result);
        } else if (option.equals("2")) {
            double result = value / 2.20462;
            System.out.printf("%.2f lbs = %.2f kg%n", value, result);
        } else {
            System.out.println("Invalid option.");
        }
    }

    private static void convertTemperature(Scanner scanner) {
        System.out.println("1. Celsius to Fahrenheit");
        System.out.println("2. Fahrenheit to Celsius");
        System.out.print("Choose: ");
        String option = scanner.nextLine().trim();
        double value = readDouble(scanner, "Enter value: ");

        if (option.equals("1")) {
            double result = (value * 9 / 5) + 32;
            System.out.printf("%.2f C = %.2f F%n", value, result);
        } else if (option.equals("2")) {
            double result = (value - 32) * 5 / 9;
            System.out.printf("%.2f F = %.2f C%n", value, result);
        } else {
            System.out.println("Invalid option.");
        }
    }

    private static double readDouble(Scanner scanner, String prompt) {
        double value = Double.NaN;
        while (Double.isNaN(value)) {
            System.out.print(prompt);
            String input = scanner.nextLine().trim();
            try {
                value = Double.parseDouble(input);
            } catch (NumberFormatException e) {
                System.out.println("Invalid number. Try again.");
            }
        }
        return value;
    }
}
