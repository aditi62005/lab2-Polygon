# lab2-Polygon
import java.util.Scanner;

interface Polygon {
    double area();
    double perimeter();
}


class Quadrilateral implements Polygon {
    protected double a, b, c, d;

    public Quadrilateral(double a, double b, double c, double d) {
        this.a = a; this.b = b; this.c = c; this.d = d;
    }

    @Override
    public double area() {
        double s = perimeter() / 2;
        return Math.sqrt((s - a) * (s - b) * (s - c) * (s - d));
    }

    @Override
    public double perimeter() {
        return a + b + c + d;
    }
}

class Triangle implements Polygon {
    protected double a, b, c;

    public Triangle(double a, double b, double c) {
        this.a = a; this.b = b; this.c = c;
    }

    @Override
    public double area() {
        double s = perimeter() / 2;
        return Math.sqrt(s * (s - a) * (s - b) * (s - c));
    }

    @Override
    public double perimeter() {
        return a + b + c;
    }
}

// Pentagon
class Pentagon implements Polygon {
    protected double side;

    public Pentagon(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return (1.0 / 4) * Math.sqrt(5 * (5 + 2 * Math.sqrt(5))) * side * side;
    }

    @Override
    public double perimeter() {
        return 5 * side;
    }
}

// Hexagon
class Hexagon implements Polygon {
    protected double side;

    public Hexagon(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return ((3 * Math.sqrt(3)) / 2) * side * side;
    }

    @Override
    public double perimeter() {
        return 6 * side;
    }
}

// Octagon
class Octagon implements Polygon {
    protected double side;

    public Octagon(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return 2 * (1 + Math.sqrt(2)) * side * side;
    }

    @Override
    public double perimeter() {
        return 8 * side;
    }
}

// ---------------- Specialized Subclasses ----------------

class Rectangle extends Quadrilateral {
    protected double length, width;

    public Rectangle(double length, double width) {
        super(length, width, length, width);
        this.length = length;
        this.width = width;
    }

    @Override
    public double area() {
        return length * width;
    }

    @Override
    public double perimeter() {
        return 2 * (length + width);
    }
}

class Square extends Rectangle {
    public Square(double side) {
        super(side, side);
    }
}

class IsoscelesTriangle extends Triangle {
    public IsoscelesTriangle(double equalSide, double base) {
        super(equalSide, equalSide, base);
    }
}

class EquilateralTriangle extends Triangle {
    public EquilateralTriangle(double side) {
        super(side, side, side);
    }

    @Override
    public double area() {
        return (Math.sqrt(3) / 4) * a * a;
    }
}



public class PolygonCalculator {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        while (true) {
            System.out.println("\nPolygon Calculator");
            System.out.println("1. Triangle");
            System.out.println("2. Isosceles Triangle");
            System.out.println("3. Equilateral Triangle");
            System.out.println("4. Quadrilateral");
            System.out.println("5. Rectangle");
            System.out.println("6. Square");
            System.out.println("7. Pentagon");
            System.out.println("8. Hexagon");
            System.out.println("9. Octagon");
            System.out.println("0. Exit");
            System.out.print("Choose a polygon: ");
            int choice = sc.nextInt();

            if (choice == 0) break;

            Polygon poly = null;

            switch (choice) {
                case 1:
                    System.out.print("Enter sides a, b, c: ");
                    poly = new Triangle(sc.nextDouble(), sc.nextDouble(), sc.nextDouble());
                    break;
                case 2:
                    System.out.print("Enter equal side and base: ");
                    poly = new IsoscelesTriangle(sc.nextDouble(), sc.nextDouble());
                    break;
                case 3:
                    System.out.print("Enter side length: ");
                    poly = new EquilateralTriangle(sc.nextDouble());
                    break;
                case 4:
                    System.out.print("Enter sides a, b, c, d: ");
                    poly = new Quadrilateral(sc.nextDouble(), sc.nextDouble(), sc.nextDouble(), sc.nextDouble());
                    break;
                case 5:
                    System.out.print("Enter length and width: ");
                    poly = new Rectangle(sc.nextDouble(), sc.nextDouble());
                    break;
                case 6:
                    System.out.print("Enter side length: ");
                    poly = new Square(sc.nextDouble());
                    break;
                case 7:
                    System.out.print("Enter side length: ");
                    poly = new Pentagon(sc.nextDouble());
                    break;
                case 8:
                    System.out.print("Enter side length: ");
                    poly = new Hexagon(sc.nextDouble());
                    break;
                case 9:
                    System.out.print("Enter side length: ");
                    poly = new Octagon(sc.nextDouble());
                    break;
                default:
                    System.out.println("Invalid choice.");
            }

            if (poly != null) {
                System.out.printf("Area: %.2f\n", poly.area());
                System.out.printf("Perimeter: %.2f\n", poly.perimeter());
            }
        }

        sc.close();
        System.out.println("Exiting...");
    }
}
