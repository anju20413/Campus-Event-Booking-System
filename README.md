# Campus-Event-Booking-System
A Python and Gradio web application for booking campus event tickets, applying student discounts, calculating VAT, and generating payment receipts.

## Features
- **Object-Oriented Design:** Uses a `CampusEvent` base class and a `StudentOrder` subclass that inherits core order functionality and gives special discount for Students.
- **Automatic Student Discount:** Applies a 10% discount automatically when the subtotal is AED 50.00 or higher.
- **Bill & Tax Calculation:** Calculates subtotal, discount, 5% VAT (after discount), and final payable amount.
- **Interactive Gradio Interface:** Allows students to start an order, add multiple events with quantities, confirm payment status, and generate an itemized receipt.
-**Corrects Invalid entries**:Invalid entries shows error message.

## Required Packages
- **Python 3.10+** (includes built-in `math` module)
- **Gradio** (for the web user interface)
  
## How to Run
### Option 1: Run in Google Colab
1. Open the `CampusEvent.ipynb` notebook file in this repository and click **Open in Colab** (or upload it to Google Colab).
2. Install Gradio :
   '''!pip install gradio'''
3. Run the file and open the local URL shown in the terminal in your browser.
### Option 2: Run Locally
1. Open in Python and install required library (Gradio).
 To install Gradio:
   '''!pip install gradio'''
2. Run 'CampusEvent.ipynb' file in Python.
3. Open the local URL shown in the terminal in your browser.

## How to Use the App
1. Enter Student name and Student ID, then click 'Start new order'.
2. Enter the Event name, Price (AED), and Quantity then click 'Add item' to add it to the cart and to add more items.
3. Once all items are added to the cart, select Yes or No under 'Payment completed', then click 'Show bill' to view the
   itemized receipt and ticket approval status. If 'Payment completed' is No, the ticket will not be approved.
4. Error messages will be shown if the user enters wrong input.
