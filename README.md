def gps_tracker():
    # Initialize starting position at (0, 0)
    x, y = 0, 0

    # Define movements for each direction
    directions = {
        'N': (0, 1),  # North increases y-coordinate
        'S': (0, -1), # South decreases y-coordinate
        'E': (1, 0),  # East increases x-coordinate
        'W': (-1, 0)  # West decreases x-coordinate
    }

    print("Starting position: (0, 0)")

    while True:
        # Ask the user for input
        move = input("Enter direction (N/S/E/W) or STOP to end: ").upper()

        if move == "STOP":
            break

        # Validate the input
        if move not in directions and move not in ['N', 'S', 'E', 'W', 'north', 'south', 'east', 'west']:
            print("Invalid input. Please enter N, S, E, W, or STOP.")
            continue

        # Adjust for case-insensitive input
        if move in ['N', 'north']:
            move = 'N'
        elif move in ['S', 'south']:
            move = 'S'
        elif move in ['E', 'east']:
            move = 'E'
        elif move in ['W', 'west']:
            move = 'W'

        # Update position based on direction
        x += directions[move][0]
        y += directions[move][1]

        # Display current position
        print(f"Current position: ({x}, {y})")

    # Check if user returned to the origin
    if (x, y) == (0, 0):
        print("You have returned to the origin (0, 0).")
    else:
        print(f"Final position: ({x}, {y})")

# Run the GPS tracker function
gps_tracker()

