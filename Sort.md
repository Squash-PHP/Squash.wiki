### Radix Sort

The `radix` function sorts an array using the radix sort algorithm.

#### Parameters

- `array $arr`: The array to be sorted.

#### Return Value

Returns the sorted array.

#### Example

```php
$unsortedArray = [37, 89, 41, 65, 91, 53];
$sortedArray = $Squash->sort->radix($unsortedArray);
print_r($sortedArray); // Outputs: [37, 41, 53, 65, 89, 91]
```
#### Description
The function works by sorting the numbers in the array by each digit, starting from the least significant digit and moving towards the most significant. This is done using counting sort as a subroutine. The process continues until the array is sorted.

### Quick Sort

The `quick` function sorts an array using the quick sort algorithm.

#### Parameters

- `array $arr`: The array to be sorted.

#### Return Value

Returns the sorted array.

#### Example

```php
$unsortedArray = [3, 2, 5, 1, 4];
$sortedArray = $Squash->sort->quick($unsortedArray);
print_r($sortedArray); // Outputs: [1, 2, 3, 4, 5]
```

#### Description
The function works by selecting a 'pivot' element from the array and partitioning the other elements into two sub-arrays, according to whether they are less than or greater than the pivot. The sub-arrays are then recursively sorted. This process continues until the array is sorted.