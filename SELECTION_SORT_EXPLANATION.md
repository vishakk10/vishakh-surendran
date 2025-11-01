# Selection Sort Algorithm - Explanation

## What is Selection Sort?

Selection Sort is a simple comparison-based sorting algorithm. It divides the input list into two parts:
- **Sorted portion** (initially empty, at the left)
- **Unsorted portion** (initially the entire array, at the right)

## How It Works

The algorithm repeatedly:
1. Finds the **minimum element** from the unsorted portion
2. **Swaps** it with the first element of the unsorted portion
3. Moves the boundary between sorted and unsorted portions one position to the right

## Step-by-Step Example

Let's sort: `[64, 25, 12, 22, 11]`

**Pass 1:**
- Find minimum in `[64, 25, 12, 22, 11]` → minimum is `11` at index 4
- Swap with first element (64)
- Result: `[11, 25, 12, 22, 64]`

**Pass 2:**
- Find minimum in `[25, 12, 22, 64]` → minimum is `12` at index 2
- Swap with first element (25)
- Result: `[11, 12, 25, 22, 64]`

**Pass 3:**
- Find minimum in `[25, 22, 64]` → minimum is `22` at index 3
- Swap with first element (25)
- Result: `[11, 12, 22, 25, 64]`

**Pass 4:**
- Find minimum in `[25, 64]` → minimum is `25` at index 3
- No swap needed (already in place)
- Result: `[11, 12, 22, 25, 64]`

**Sorted!**

## Code Breakdown

### Main Function
```c
int arr[] = {64, 25, 12, 22, 11};
int n = sizeof(arr) / sizeof(arr[0]);  // Calculate array size
```
- Declares and initializes the array
- Calculates the number of elements

### Selection Sort Function
```c
void selectionSort(int arr[], int n) {
    for (i = 0; i < n - 1; i++) {           // Outer loop: n-1 passes
        min_idx = i;                         // Assume first element is minimum
        for (j = i + 1; j < n; j++) {       // Inner loop: find actual minimum
            if (arr[j] < arr[min_idx]) {
                min_idx = j;                 // Update minimum index
            }
        }
        swap(&arr[min_idx], &arr[i]);       // Swap minimum with first unsorted
    }
}
```

**Outer Loop (i):** Controls which position we're filling (0 to n-2)
**Inner Loop (j):** Searches for the minimum in the unsorted portion (i+1 to n-1)

### Swap Function
```c
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
```
Uses pointers to swap two values in memory.

## Time Complexity

- **Best Case:** O(n²) - Even if array is sorted, still checks all elements
- **Average Case:** O(n²)
- **Worst Case:** O(n²)

**Why O(n²)?**
- Outer loop runs n-1 times
- Inner loop runs (n-1) + (n-2) + ... + 1 = n(n-1)/2 times
- Total comparisons: approximately n²/2

## Space Complexity

- **O(1)** - Only uses a constant amount of extra space (variables i, j, min_idx, temp)
- Sorts **in-place** (doesn't need extra array)

## Characteristics

✅ **Advantages:**
- Simple to understand and implement
- Works well on small datasets
- Performs well on arrays with expensive swap operations (only n-1 swaps maximum)
- In-place sorting (no extra memory needed)

❌ **Disadvantages:**
- Inefficient for large datasets (O(n²) time)
- Not stable (may change relative order of equal elements)
- Always performs O(n²) comparisons, even if array is already sorted

## When to Use

- Small datasets (< 20 elements)
- When memory is limited (in-place sorting)
- When swap operations are expensive (minimizes swaps)
- Educational purposes (easy to understand)

## Comparison with Other Algorithms

| Algorithm      | Best Case | Average Case | Worst Case | Space | Stable |
|---------------|-----------|--------------|------------|-------|--------|
| Selection Sort| O(n²)     | O(n²)        | O(n²)      | O(1)  | No     |
| Bubble Sort   | O(n)      | O(n²)        | O(n²)      | O(1)  | Yes    |
| Insertion Sort| O(n)      | O(n²)        | O(n²)      | O(1)  | Yes    |
| Quick Sort    | O(n log n)| O(n log n)   | O(n²)      | O(log n)| No   |
| Merge Sort    | O(n log n)| O(n log n)   | O(n log n) | O(n)  | Yes    |

## How to Compile and Run

```bash
# Compile
gcc selection_sort.c -o selection_sort

# Run
./selection_sort
```

## Expected Output

```
Original array: 64 25 12 22 11 
Pass 1: 11 25 12 22 64 
Pass 2: 11 12 25 22 64 
Pass 3: 11 12 22 25 64 
Pass 4: 11 12 22 25 64 
Sorted array: 11 12 22 25 64
```
