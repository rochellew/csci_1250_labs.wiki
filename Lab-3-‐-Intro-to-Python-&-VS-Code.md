# Lab 3

Hello! Welcome to our third lab in CSCI 1250. Detailed below is some information and instructions for this lab. Please let me know if you have any questions, and have fun :)

## Lab Intro
This lab is designed to familiarize you with navigating a Python application within Visual Studio Code. One crucial component of this lab is this: *I have done most of this code for you*. 

While it is NOT important or imperative that you understand every little thing this program does (hell, we have only talked about `print()` so far), I want you all to feel comfortable navigating a program and modifying it to do what you need.

So, chekc out the instructions below to get started. 

## Instructions

1. Create a folder called `lab3` wherever you are keeping your work for CSCI 1250
2. Open that folder in VS Code
3. Once opened, create a file called `last_first_lab3.py`, replacing `last` and `first` with your last and first name, respectively
    - E.g., if your name is John Cena, you'd call your file `cena_john_lab3.py`. 
4. Copy the code shown below and paste it into your `.py` file
    - _Note: Click the little clipboard icon to copy it all at once without the need to highlight_
5. Read through the code -- there will be some errors; we're gonna fix those, so don't worry!
6. Look at the large comment block at the top of the code -- replace `YOUR NAME HERE` after the 'Developer' label with your name
7. Locate each of the `TODO` comments and complete the tasks they describe
    - _Hint: For formatting numbers like in `TODO 5`, do a little research on Python's `f-string`_
    - _Note: `TODO` is a very common placeholder in code -- it signifies work that you, the developer, needs TO DO later_
    - As you complete the `TODO` tasks, remove any `TODO` comments from the code by deleting that line 
8. Save your work, and run the application with different inputs to see what you were able to add to complete the food ordering app!
9. Submit your `.py` file to the D2L drop box by the specified due time
10. (Required) Ask me for help if you need it!

## Code to Copy
```python
"""
CSCI 1250 - Computational Thinking Lab
Campus Food Delivery System

Original Author: William H. Rochelle
Developer: YOUR NAME HERE

INSTRUCTIONS:
Your job is to complete the TODO sections by following the pseudocode comments.
Use print() statements to display the required information to the user.

The system is mostly complete - you just need to add the user-facing messages
and feedback based on the logic that's already implemented.
"""

import datetime

def main():
    print("Welcome to Campus Food Delivery System")
    print("=" * 50)
    
    # Get current time for delivery scheduling
    current_hour = datetime.datetime.now().hour
    
    # Restaurant selection
    print("\nAvailable Restaurants:")
    print("1. Mario's Pizza Palace")
    print("2. Healthy Harvest Bowls") 
    print("3. Burger Barn")
    print("4. Taco Fiesta")
    
    restaurant_choice = input("\nSelect restaurant (1-4): ")
    
    # TODO 1: Display restaurant name and hours

    if restaurant_choice == "1":
        # TODO: Print the name of that restaurant
        # TODO: Print the hours 11 AM - 11 PM
    elif restaurant_choice == "2":
        # TODO: Print the name of that restaurant
        # TODO: Print the hours 9 AM - 9 PM
    elif restaurant_choice == "3":
        # TODO: Print the name of that restaurant
        # TODO: Print the hours 10 AM - 12 AM
    elif restaurant_choice == "4":
        # TODO: Print the name of that restaurant
        # TODO: Print the hours 11 AM - 10 PM
    else:
        # TODO: Print "Invalid Selection"
        return # this exits the program

    # Check if restaurant is open
    is_open = check_restaurant_hours(restaurant_choice, current_hour)
    
    if not is_open:
        # TODO 2: Restaurant closed message
        # PSEUDOCODE:
        # PRINT "Sorry, this restaurant is currently closed."
        # PRINT "Please try again during business hours."
        # RETURN (exit the program)
        
        # YOUR CODE HERE:
        
        return
    
    # TODO 3: Restaurant open confirmation
    # PSEUDOCODE:
    # PRINT "Great! The restaurant is currently open."
    # PRINT empty line for spacing
    
    # YOUR CODE HERE:
    
    
    # Menu selection based on restaurant
    show_menu(restaurant_choice)
    
    item = input("Enter menu item number: ")
    quantity = input("Enter quantity: ")
    
    # Calculate order details
    price_per_item = get_item_price(restaurant_choice, item)
    
    if price_per_item == 0:
        # TODO 4: Invalid item message
        # PSEUDOCODE:
        # PRINT "Invalid menu item selected."
        # RETURN (exit the program)
        
        # YOUR CODE HERE:
        
        return
    
    # Calculate totals
    subtotal = price_per_item * int(quantity)
    delivery_fee = 2.99
    tax = subtotal * 0.08
    total = subtotal + delivery_fee + tax
    
    # TODO 5: Order summary
    # PSEUDOCODE:
    # PRINT "=" * 30
    # PRINT "ORDER SUMMARY"
    # PRINT "=" * 30
    # PRINT "Subtotal: $" + subtotal (formatted to 2 decimal places)
    # PRINT "Delivery Fee: $" + delivery_fee (formatted to 2 decimal places) 
    # PRINT "Tax: $" + tax (formatted to 2 decimal places)
    # PRINT "-" * 30
    # PRINT "Total: $" + total (formatted to 2 decimal places)
    # PRINT empty line
    
    # YOUR CODE HERE:

    # Delivery location
    location = input("Enter delivery location (Dorm/Library/Student Center/Gym): ")
    
    # Calculate delivery time
    delivery_time = calculate_delivery_time(location, current_hour)
    
    # TODO 6: Delivery confirmation
    # PSEUDOCODE:
    if delivery_time > 0:
        # TODO: Print "Order confirmed!"
        # TODO: Print "Estimated delivery time: " + delivery_time + " minutes"
        # TODO: Print "Delivering to: " + location
        if delivery_time > 30:
            # TODO: Print "Note: Delivery may take longer due to high demand"
    else:
        # TODO: Print an invalid location message
        # TODO: Print "Available locations: Dorm, Library, Student Center, Gym"

    
    # TODO 7: Final thank you message
    # PSEUDOCODE:
    # PRINT empty line
    # PRINT "Thank you for using Campus Food Delivery!"
    # PRINT "Track your order at: www.campusfood.edu/track"
    
    # YOUR CODE HERE:

def check_restaurant_hours(restaurant_choice, current_hour):
    """Returns True if restaurant is open, False if closed"""
    if restaurant_choice == "1":  # Mario's Pizza Palace
        return 11 <= current_hour <= 23
    elif restaurant_choice == "2":  # Healthy Harvest Bowls
        return 9 <= current_hour <= 21
    elif restaurant_choice == "3":  # Burger Barn
        return 10 <= current_hour <= 24 or current_hour == 0
    elif restaurant_choice == "4":  # Taco Fiesta
        return 11 <= current_hour <= 22
    return False


def show_menu(restaurant_choice):
    """Displays the menu for the selected restaurant"""
    print("\n--- MENU ---")
    
    if restaurant_choice == "1":  # Mario's Pizza Palace
        print("1. Margherita Pizza - $12.99")
        print("2. Pepperoni Pizza - $14.99")
        print("3. Supreme Pizza - $16.99")
        print("4. Garlic Bread - $6.99")
        
    elif restaurant_choice == "2":  # Healthy Harvest Bowls
        print("1. Mediterranean Bowl - $11.99")
        print("2. Asian Fusion Bowl - $12.99")
        print("3. Protein Power Bowl - $13.99")
        print("4. Green Goddess Smoothie - $7.99")
        
    elif restaurant_choice == "3":  # Burger Barn
        print("1. Classic Cheeseburger - $9.99")
        print("2. BBQ Bacon Burger - $12.99")
        print("3. Veggie Burger - $10.99")
        print("4. Loaded Fries - $6.99")
        
    elif restaurant_choice == "4":  # Taco Fiesta
        print("1. Chicken Tacos (3) - $8.99")
        print("2. Beef Burrito - $10.99")
        print("3. Veggie Quesadilla - $9.99")
        print("4. Chips & Guac - $5.99")


def get_item_price(restaurant_choice, item):
    """Returns the price of the selected item"""
    prices = {
        "1": {"1": 12.99, "2": 14.99, "3": 16.99, "4": 6.99},
        "2": {"1": 11.99, "2": 12.99, "3": 13.99, "4": 7.99},
        "3": {"1": 9.99, "2": 12.99, "3": 10.99, "4": 6.99},
        "4": {"1": 8.99, "2": 10.99, "3": 9.99, "4": 5.99}
    }
    
    return prices.get(restaurant_choice, {}).get(item, 0)


def calculate_delivery_time(location, current_hour):
    """Calculates delivery time based on location and current time"""
    base_times = {
        "Dorm": 15,
        "Library": 20, 
        "Student Center": 10,
        "Gym": 25
    }
    
    if location not in base_times:
        return 0  # Invalid location
    
    delivery_time = base_times[location]
    
    # Add extra time during peak hours (12-1 PM and 6-8 PM)
    if (12 <= current_hour <= 13) or (18 <= current_hour <= 20):
        delivery_time += 15
        
    return delivery_time


# Run the program
if __name__ == "__main__":
    main()
```