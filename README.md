# Python List Operations

This is a beginner-friendly Python program that demonstrates common list operations such as appending, inserting, extending, removing, sorting, and finding an index.

---

## Features
- Creates an **empty list**.
- **Appends** elements to the list.
- **Inserts** an element at a specific position.
- **Extends** the list with another list.
- **Removes** the last element.
- **Sorts** the list in ascending order.
- **Finds and prints** the index of a specific element.

---

## Code

```python
# Create an empty list
my_list = []

# Append elements 10, 20, 30, 40
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)

# Insert 15 at the second position (index 1)
my_list.insert(1, 15)

# Extend with another list [50, 60, 70]
my_list.extend([50, 60, 70])

# Remove the last element
my_list.pop()

# Sort in ascending order
my_list.sort()

# Find the index of 30
index_of_30 = my_list.index(30)

# Print the final list and the index
print("Final list:", my_list)
print("Index of 30:", index_of_30)
#Result
Final list: [10, 15, 20, 30, 40, 50, 60]
Index of 30: 3
