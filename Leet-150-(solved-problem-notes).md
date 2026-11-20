1) Merge Sorted Array

Used three pointers to traverse both sorted arrays backwards, comparing elements and placing the larger element at the end of nums1. Handled equal elements by placing both, and handled the edge case where nums1 is empty. Finally, copied any remaining elements from nums2 into nums1.

2) Remove element 

Used two pointers: i to traverse the array and index to track the position for the next valid element. Whenever an element is not equal to val, copied it to nums[index] and incremented index. Finally, returned index as the count of elements remaining after removing val.

3) [Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)

Find the count of each element, keep only 2 times at most if count is >= 2. increment the index by count to get next distinct element.