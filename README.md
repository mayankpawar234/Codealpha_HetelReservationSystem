import java.io.*;
import java.util.*;

enum RoomCategory {
    STANDARD, DELUXE, SUITE
}

class Room implements Serializable {
    int roomNumber;
    RoomCategory category;
    double price;
    boolean isAvailable;
    Room(int roomNumber, RoomCategory category, double price) {
        this.roomNumber = roomNumber;
        this.category = category;
        this.price = price;
        this.isAvailable = true;
    }
}

class Booking implements Serializable {
    String bookingId;
    String customerName;
    Room room;
    boolean paymentDone;
    Booking(String bookingId, String customerName, Room room, boolean paymentDone) {
        this.bookingId = bookingId;
        this.customerName = customerName;
        this.room = room;
        this.paymentDone = paymentDone;
    }
}

class Hotel {
    private List<Room> rooms;
    private List<Booking> bookings;
    private static final String ROOMS_FILE = "rooms.dat";
    private static final String BOOKINGS_FILE = "bookings.dat";
    Hotel() {
        rooms = loadRooms();
        bookings = loadBookings();
        if (rooms.isEmpty()) {
            initializeRooms();
        }
    }
    private void initializeRooms() {
        rooms.add(new Room(101, RoomCategory.STANDARD, 2000));
        rooms.add(new Room(102, RoomCategory.DELUXE, 3500));
        rooms.add(new Room(103, RoomCategory.SUITE, 5000));
        saveRooms();
    }
    public void searchRooms(RoomCategory category) {
        System.out.println("Available " + category + " rooms:");
        for (Room r : rooms) {
            if (r.category == category && r.isAvailable) {
                System.out.println("Room " + r.roomNumber + " - ₹" + r.price);
            }
        }
    }
    public void bookRoom(String customerName, RoomCategory category) {
        for (Room r : rooms) {
            if (r.category == category && r.isAvailable) {
                String bookingId = "B" + (bookings.size() + 1);
                r.isAvailable = false;
                boolean paymentStatus = simulatePayment(r.price);
                bookings.add(new Booking(bookingId, customerName, r, paymentStatus));
                saveRooms();
                saveBookings();
                System.out.println("Booking successful! ID: " + bookingId);
                return;
            }
        }
        System.out.println("No available rooms in this category.");
    }
    public void cancelBooking(String bookingId) {
        for (Booking b : bookings) {
            if (b.bookingId.equals(bookingId)) {
                b.room.isAvailable = true;
                bookings.remove(b);
                saveRooms();
                saveBookings();
                System.out.println("Booking cancelled.");
                return;
            }
        }
        System.out.println("Booking not found.");
    }
    public void viewBookings() {
        if (bookings.isEmpty()) {
            System.out.println("No bookings found.");
            return;
        }
        for (Booking b : bookings) {
            System.out.println(b.bookingId + " | " + b.customerName + " | " +
                    b.room.category + " | Room " + b.room.roomNumber + " | Paid: " + b.paymentDone);
        }
    }
    private boolean simulatePayment(double amount) {
        System.out.println("Processing payment of ₹" + amount + "...");
        return true; // Always successful for simulation
    }
    @SuppressWarnings("unchecked")
    private List<Room> loadRooms() {
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(ROOMS_FILE))) {
            return (List<Room>) ois.readObject();
        } catch (Exception e) {
            return new ArrayList<>();
        }
    }

   @SuppressWarnings("unchecked")
    private List<Booking> loadBookings() {
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(BOOKINGS_FILE))) {
            return (List<Booking>) ois.readObject();
        } catch (Exception e) {
            return new ArrayList<>();
        }
    }
    private void saveRooms() {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(ROOMS_FILE))) {
            oos.writeObject(rooms);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

   private void saveBookings() {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(BOOKINGS_FILE))) {
            oos.writeObject(bookings);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Hotel hotel = new Hotel();
        Scanner sc = new Scanner(System.in);
  while (true) {
            System.out.println("\n--- Hotel Booking System ---");
            System.out.println("1. Search Rooms");
            System.out.println("2. Book Room");
            System.out.println("3. Cancel Booking");
            System.out.println("4. View Bookings");
            System.out.println("5. Exit");
            System.out.print("Choose: ");
            int choice = sc.nextInt();
            switch (choice) {
                case 1:
                    System.out.print("Enter category (STANDARD, DELUXE, SUITE): ");
                    hotel.searchRooms(RoomCategory.valueOf(sc.next().toUpperCase()));
                    break;
                case 2:
                    System.out.print("Enter your name: ");
                    String name = sc.next();
                    System.out.print("Enter category (STANDARD, DELUXE, SUITE): ");
                    hotel.bookRoom(name, RoomCategory.valueOf(sc.next().toUpperCase()));
                    break;
                case 3:
                    System.out.print("Enter Booking ID: ");
                    hotel.cancelBooking(sc.next());
                    break;
                case 4:
                    hotel.viewBookings();
                    break;
                case 5:
                    System.out.println("Goodbye!");
                    sc.close();
                    return;
                default:
                    System.out.println("Invalid choice.");
            }
        }
    }
}
