# Leetcode-Move-Zeroes
Strings and Arrays



Given an integer array nums, move all 0's to the end of it while maintaining the relative order of the non-zero elements.

Note that you must do this in-place without making a copy of the array.

 

Example 1:

Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]
Example 2:

Input: nums = [0]
Output: [0]


class Solution(object):
    def moveZeroes(self, nums):
        """
        :type nums: List[int]
        :rtype: None Do not return anything, modify nums in-place instead.
        """
        lst = []
        lst1 = []
        for num in nums:
            if num != 0 :
                lst.append(num)
            elif num == 0:
                lst1.append(num)
        nums[:] = lst + lst1
            

