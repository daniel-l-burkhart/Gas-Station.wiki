## Objectives
• Learn to design your own concurrent system from scratch. • Learn to promote safety and liveliness

## Instructions

1. Read Chapter 8. All of it.

2. Exercises 8.2 and 8.3 detail an account of a self-service gas station. Use the following details in addition to the book’s description.

3. Customers pull into the gas station and look at the pumps. If one is open, they pull in. If not, they queue up behind a vehicle at an occupied pump. Once at the pump, they select a desired amount of gas (1 gallon, 2 gallons, or 3 gallons). If the amount of gas is correctly deposited, the customer goes inside the station to pay the cashier (there’s no pay-at-the- pump in this story). If the amount of gas is not correct (for example, the underground gas tank is short on gas), then the customer gets upset and an error should be thrown).

4. Below the gas station is an underground gas tank that holds 50 gallons of gas (please ignore the scale problems in this story). If the underground tank has less than 10 gallons, the tank is refilled back up to 50.

5. Model this system with 4 cars, 2 pumps, 1 underground tank, and 1 gas station attendant in a similar manner to how we have written past assignments and class work.