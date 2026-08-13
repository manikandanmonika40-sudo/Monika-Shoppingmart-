# Monika-Shoppingmart-
Project review 
import java.util.*;

public class OnlineShoppingApp {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        ArrayList<Product> products = new ArrayList<>();

        products.add(new Product(1, "Laptop", 55000));
        products.add(new Product(2, "Mobile", 25000));
        products.add(new Product(3, "Headphones", 2000));
        products.add(new Product(4, "Keyboard", 1200));
        products.add(new Product(5, "Mouse", 800));

        ArrayList<Product> cart = new ArrayList<>();

        int choice;

        do {
            System.out.println("\n===== ONLINE SHOPPING =====");
            System.out.println("1. View Products");
            System.out.println("2. Add to Cart");
            System.out.println("3. View Cart");
            System.out.println("4. Checkout");
            System.out.println("5. Exit");
            System.out.print("Enter choice: ");

            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    System.out.println("\n--- Products ---");

                    for (Product p : products) {
                        System.out.println(
                            p.id + ". " + p.name + " - Rs." + p.price
                        );
                    }
                    break;

                case 2:
                    System.out.print("Enter product ID: ");
                    int id = sc.nextInt();

                    boolean found = false;

                    for (Product p : products) {
                        if (p.id == id) {
                            cart.add(p);
                            System.out.println(
                                p.name + " added to cart!"
                            );
                            found = true;
                            break;
                        }
                    }

                    if (!found) {
                        System.out.println("Product not found.");
                    }
                    break;

                case 3:
                    System.out.println("\n--- Your Cart ---");

                    if (cart.isEmpty()) {
                        System.out.println("Cart is empty.");
                    } else {
                        double total = 0;

                        for (Product p : cart) {
                            System.out.println(
                                p.name + " - Rs." + p.price
                            );
                            total += p.price;
                        }

                        System.out.println("----------------");
                        System.out.println("Total = Rs." + total);
                    }
                    break;

                case 4:
                    if (cart.isEmpty()) {
                        System.out.println("Cart is empty.");
                    } else {
                        double total = 0;

                        for (Product p : cart) {
                            total += p.price;
                        }

                        System.out.println(
                            "Order placed successfully!"
                        );
                        System.out.println(
                            "Amount to pay: Rs." + total
                        );

                        cart.clear();
                    }
                    break;

                case 5:
                    System.out.println("Thank you for shopping!");
                    break;

                default:
                    System.out.println("Invalid choice.");
            }

        } while (choice != 5);

        sc.close();
    }
}

class Product {

    int id;
    String name;
    double price;

    Product(int id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }
}
