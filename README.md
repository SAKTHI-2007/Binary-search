
arr = [25, 58, 60, 71, 75, 78, 80]

key = int(input("Enter the element to search: "))

low = 0
high = len(arr) - 1

while low <= high:

    mid = (low + high) // 2

    if arr[mid] == key:
        print("Element found at index", mid)
        break

    elif arr[mid] < key:
        low = mid + 1

    else:
        high = mid - 1

else:
    print("Element not found")
