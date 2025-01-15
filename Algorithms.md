# Sorting Algorithms

Sorting algorithms arrange elements in a specified order. The following sorting algorithms are implemented:

## Bubble Sort

Bubble Sort is a simple comparison-based sorting algorithm.

### Example Usage
```
int[] array = {64, 34, 25, 12, 22};
SortingAlgorithms.bubbleSort(array); // Now array is sorted: {12, 22, 25, 34, 64}
```

# Selection Sort

Selection Sort divides the input list into two parts: a sorted part and an unsorted part.

### Example Usage
```
int[] array = {64, 34, 25, 12, 22};
SortingAlgorithms.selectionSort(array); // Now array is sorted: {12, 22, 25, 34, 64}
```
# Searching Algorithms

Searching algorithms are used to find an element within a data structure.

## Linear Search

Linear Search checks each element sequentially.

### Example Usage
```
int index = SearchingAlgorithms.linearSearch(array, target); // Returns index or -1 if not found.
```

# Binary Search

Binary Search works on sorted arrays by eliminating half of the search space.

### Example Usage
```
int index = SearchingAlgorithms.binarySearch(sortedArray, target); // Returns index or -1 if not found.
```