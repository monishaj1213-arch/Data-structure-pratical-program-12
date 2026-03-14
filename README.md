# Experiment 1: List ADT using arrays (lists in Python)
class ListADT:
    def __init__(self):
        self.items = []

    def insert(self, index, element):
        self.items.insert(index, element)

    def delete(self, index):
        return self.items.pop(index)

    def get(self, index):
        return self.items[index]

# Example usage
list_adt = ListADT()
list_adt.insert(0, 10)
list_adt.insert(1, 20)
print(list_adt.get(0))  # Output: 10# Data-structure-pratical-program-12
