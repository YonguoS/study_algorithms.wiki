1. 盛水最多的容器（https://leetcode-cn.com/problems/container-with-most-water/）   
巧用双指针法来避免二重循环： 
```
    def maxArea(self, height):
        """
        :type height: List[int]
        :rtype: int
        """
        max_area, l, r = 0, 0, len(height) - 1
        while l < r:
            curr_area = min(height[l], height[r]) * (r - l)
            max_area = max(max_area, curr_area)
            if height[l] > height[r]:
                r -= 1
            else:
                l += 1
        return max_area
```
2. 移动零（https://leetcode-cn.com/problems/move-zeroes/）   
核心思想是先把非0的元素归位，最后剩余的位置补0即可。

3. 爬楼梯（https://leetcode-cn.com/problems/climbing-stairs/）   
核心思想是思考推導公式，并以合适的方法实现（傻递归不可取）。