1)Merge Sorted Array

Used three pointers to traverse both sorted arrays backwards, comparing elements and placing the larger element at the end of nums1. Handled equal elements by placing both, and handled the edge case where nums1 is empty. Finally, copied any remaining elements from nums2 into nums1.