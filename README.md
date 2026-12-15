# 1Main.java

public class Main {
    public static void main(String[] args) {

        // Create a full-time employee
        FullTimeEmployee fullTime =
            new FullTimeEmployee(1, "John", 500000, 100000);

        // Create a part-time employee
        PartTimeEmployee partTime =
            new PartTimeEmployee(2, "Mary", 0, 80, 5000);

        // Display full-time employee details
        System.out.println("FULL-TIME EMPLOYEE");
        System.out.println("ID: " + fullTime.getId());
        System.out.println("Name: " + fullTime.getName());
        System.out.println("Salary: " + fullTime.calculateSalary());

        System.out.println();

        // Display part-time employee details
        System.out.println("PART-TIME EMPLOYEE");
        System.out.println("ID: " + partTime.getId());
        System.out.println("Name: " + partTime.getName());
        System.out.println("Salary: " + partTime.calculateSalary());
    }
}
