public class Solution {
    public int[] searchRange(int[] nums, int target) {
        int[] res = new int[2];
        res[0] = searchLeft(nums, target);
        res[1] = searchRight(nums, target);
        
        return res;
    }
    
    public int searchLeft(int[] A, int target){
        int low = 0, high = A.length-1;
        
        while(low <= high){
            int mid = (low+high)/2;
            if(A[mid] == target){
                if(mid == 0) return mid;
                else if(A[mid-1] == target){
                    high = mid - 1;
                }
                else return mid;
            }
            else if(A[mid] < target) low = mid + 1;
            else high = mid - 1;
        }
        return -1;
    }
    
        public int searchRight(int[] A, int target){
        int low = 0, high = A.length-1;
        
        while(low <= high){
            int mid = (low+high)/2;
            if(A[mid] == target){
                if(mid == A.length-1) return mid;
                else if(A[mid+1] == target){
                    low = mid + 1;
                }
                else return mid;
            }
            else if(A[mid] < target) low = mid + 1;
            else high = mid - 1;
        }
        return -1;
    }
}