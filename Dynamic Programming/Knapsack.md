
## 0/1 Knapsack

### Problem Statement

- Each item can be picked **at most once**    
- Maximize total value
- Total weight ≤ W

### Choice Diagram:

![[Pasted image 20260125140744.png]]
### Recursion Approach

- Base Condition: 
		Think about least possible values. In this case the array can be empty or the bag(W) can be 0
- Recursion Logic:
		Think about the choice diagram. When we see the nth item. If the item is more weight than the bag, we have no choice but to skip the item. But if the item can fit in the bag then we have the choice to take the item or not take it. So we compute both version and return the max value. 

```java
int[] val = { 1, 2, 3 };
int[] wt = { 4, 5, 1 };
int W = 4, n= val.length;

int knapsack(int[] val, int[] wt, int W, int n){
	if(n==0 || W==0) return 0;
	
	if(W<wt[n-1]){
		return knapsack(val, wt, W, n-1); // Exclude item
	}else{
	
		return Math.max(knapsack(val,wt,W,n-1), val[n-1] + knapsack(val,wt,W-wt[n-1], n-1));	// max(Exclude item, Include Item)
	}
	
}

```

### Memoization

To memoize think about the variables in the function. In this case n and W. Only those two are changing along the recursion tree. So it is possible that with same values the function is called multiple times. So it will save time if we save the value once we compute a function with some value and use it further when we need it again.

Suppose we compute a function `knapsack(val,wt, 4,3)` so we store it in a matrix `dp[3][4]`
so when we need it we can only check the matrix if it is already computed or not.

```java
int[] val = { 1, 2, 3 };
int[] wt = { 4, 5, 1 };
int W = 4, n= val.length;

int[][] dp = new int[n+1][W+1];

int knapsack(int[] val, int[] wt, int W, int n, int[][] dp){
	if(n==0 || W==0) return 0;
	
	if(dp[n][W]!= -1) return dp[n][W];
	
	if(W<wt[n-1]){
		dp[n][W] =knapsack(val, wt, W, n-1); // Exclude item
	}else{
	
		dp[n][W] = Math.max(knapsack(val,wt,W,n-1, dp), val[n-1] + knapsack(val,wt,W-wt[n-1], n-1, dp));	// max(Exclude item, Include Item)
	}
	
	return dp[n][W];
}
```

At this point, the DP problem is already solved. it is upto the user or interviewer to ask for Top Down Approach. But this solution is also valid.

### Top Down Approach

To convert the Recursion Approach to Tabulation we need to remove the recursion with for loops and change base condition to initialization of array.

- Create 2D  array same as memoization.
- Change n to i and W to j.
- Convert base condition to initialization. So when n = 0 value is 0 . loop through the array and make first column `dp[i][0]` as 0. Same with column. As when `W==0` answer is 0. So we put first row as 0 , where value of j is 0, `dp[0][j]`.
- convert recursion function to assigning statements
- Make n -> i and W -> j.
- Return `dp[n][W]`.  `dp[n][W]` means when array is of length n and Space for bag is W, what is the answer. 

```java
int knapsack(int W, int[] val, int wt[], int n) {
	int[][] dp = new int[n + 1][W + 1];
	// Base Condition to Initialization
	for (int i = 0; i < n + 1; i++) {
		dp[i][0] = 0;
	}
	for (int i = 0; i < W + 1; i++) {
		dp[0][i] = 0;
	}
	
	for (int i = 1; i < n + 1; i++) {
		for (int j = 1; j < W + 1; j++) {
			// Same Recursion logic only with statement n->i, W->j
			if (j < wt[i - 1]) {
				dp[i][j] = dp[i - 1][j];
			} else {
				dp[i][j] = Math.max(dp[i - 1][j], val[i - 1] + dp[i - 1][j - wt[i - 1]]);
			}
		}
	}
	return dp[n][W]; // We get the answer at the end of the loop
}
```

### Variations of 0/1 Knapsack

#### Subset Sum 

##### Problem Statement
	Is there a subset with sum = S?

Question is same as 0/1 Knapsack only difference being as boolean return type not maximum value.
One array is given and one Sum is given. If it is possible to create a subset of that value.

##### Solution
	Think about initialization here, when n==0 is subset possible? No, so put dp[i][0] as false and when S==0 is subset possible? Yes, as {} is also a subset. So put dp[0][i] as true. Then instead of finding max value we find if it is possible. change max functio to (OR) || between the two values 

```java
boolean subsetSum(int sum, int[] arr) {
	int n = arr.length;
	boolean[][] dp = new boolean[n + 1][sum + 1];
	for (int i = 0; i < sum + 1; i++) {
		dp[0][i] = false;
	}
	// Remember dp[0][0] is true so we run to put dp[i][0] = true later
	for (int i = 0; i < n + 1; i++) {
		dp[i][0] = true;
	}
	
	for (int i = 1; i < n + 1; i++) {
		for (int j = 1; j < sum + 1; j++) {
			if (j < arr[i - 1]) {
				dp[i][j] = dp[i - 1][j];
			} else {
				dp[i][j] = dp[i - 1][j] || dp[i - 1][j - arr[i - 1]];
			}
		}
	}
	return dp[n][sum];
}
```

#### Equal Sum partition 

##### Problem Statement
	Can we make two subsets of same sum?

##### Solution
	Same as Subset sum. Find total sum of the array and divede it by 2. Now we have to find if a subset can be formed with this sum.

```java
boolean equalSumPartition( int[] arr) {
	int n = arr.length, totalSum =0;
	for(int i:arr){
		totalSum +=i;
	}
	int sum = totalSum/2;
	
	boolean[][] dp = new boolean[n + 1][sum + 1];
	for (int i = 0; i < sum + 1; i++) {
		dp[0][i] = false;
	}
	// Remember dp[0][0] is true so we run to put dp[i][0] = true later
	for (int i = 0; i < n + 1; i++) {
		dp[i][0] = true;
	}
	
	for (int i = 1; i < n + 1; i++) {
		for (int j = 1; j < sum + 1; j++) {
			if (j < arr[i - 1]) {
				dp[i][j] = dp[i - 1][j];
			} else {
				dp[i][j] = dp[i - 1][j] || dp[i - 1][j - arr[i - 1]];
			}
		}
	}
	return dp[n][sum];
}
```

#### Count Subsets with given Sum

##### Problem statement
	Find the number of subsets with given sum

##### Solution
	At initialization, when S == 0, the count of subset is 1. {} is also a subset. So now at each stage we add the count by including and excluding the number.

```java
int countSubsetSum(int Sum, int[] arr, int n) {
	int[][] dp = new int[n + 1][Sum + 1];
    for (int i = 0; i < Sum + 1; i++) {
      dp[0][i] = 0;
    }
    for (int i = 0; i < n + 1; i++) {
      dp[i][0] = 1;
    }
	for (int i = 1; i < n + 1; i++) {
	  for (int j = 1; j < Sum + 1; j++) {
        if (j < arr[i - 1]) {
          dp[i][j] = dp[i - 1][j];
        } else {
          dp[i][j] = dp[i - 1][j] + dp[i - 1][j - arr[i - 1]];
        }
      }
    }
    return dp[n][Sum];
}

```

