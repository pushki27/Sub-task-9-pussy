# Ask the user to enter a letter

letter = input("Enter a letter (A-Z): ").upper()

# Variable to check whether matches are found

found = False

try:

    # Open the file

    with open("components_data.txt", "r") as file:

        print("\nFiltered Components:")

        # Read each line

        for line in file:

            line = line.strip()

            # Skip empty lines

            if line == "":

                continue

            # Separate component ID and voltage

            component_id, voltage = line.split(",")

            # Check if the ID starts with the entered letter

            if component_id.upper().startswith(letter):

                print(f"Component ID: {component_id}, Voltage: {voltage}")

                found = True

    # If no matches were found

    if not found:

        print(f"\nNo components found with IDs starting with '{letter}'.")

# Handle file errors

except FileNotFoundError:

    print("Error: components_data.txt was not found.")
