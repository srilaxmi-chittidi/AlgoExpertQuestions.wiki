Write a function that takes in a non-empty, unordered array of positive integers and returns the array's majority element without sorting the array and without using more than constant space.

An array's majority element is an element of the array that appears in over half of its indices. Note that the most common element of an array( the element that appears the most times in the array) isn't necessarily the array's majority element; for example, the arrays [3,2,2,1] and [3,4,2,2,1] both have 2 as their most common element, yet neither of these arrays have a majority element, because neither 2 nor any other element appears in over half of the respective arrays indices.

You can assume that the input array will always have a majority element.

Sample Input : array = [1,2,3,2,2,1,2]

Output : 2 // 2 occurs in 4/7 array indices, making it the majority element

Test case 1: array : [2]
Test case 2: array : [1,2,1]
Test case 3: array : [3,3,1]
Test case 4: array : [4,5,5]
Test case 5: array : [1,2,3,2,2,1,2]
Test case 6: array : [1,2,3,2,3,2,2,4,2]
Test case 7: array : [1,1,1,1,1,1,1]
Test case 8: array : [5,4,3,2,1,1,1,1,1]
Test case 9: array : [1,1,1,1,1,5,4,3,2]
Test case 10: array : [1,1,1,1,2,2,2,2,2]
Test case 11: array : [435, 6543, 6543, 435, 535, 6543, 6543, 12, 43, 6543, 6543]
Test case 12: array : [1, 2, 2, 2, 1]
Test case 13: array : [1, 2, 3, 4, 4, 4, 4, 4, 4, 4, 3, 2, 1]
Test case 14: array : [1, 2, 3, 2, 2, 4, 2, 2, 5, 2, 1]