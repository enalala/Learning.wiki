# 1 ATM
- **Pooja** would like to withdraw X $US from an ATM. The cash machine will only accept the transaction if X is a multiple of 5, and Pooja's account balance has enough cash to perform the withdrawal transaction (including bank charges). For each successful withdrawal the bank charges 0.50 $US. Calculate **Pooja's** account balance after an attempted transaction.

- Input
Positive integer 0 < X <= 2000 - the amount of cash which Pooja wishes to withdraw.

Nonnegative number 0<= Y <= 2000 with two digits of precision - Pooja's initial account balance.

- Output
Output the account balance after the attempted transaction, given as a number with two digits of precision. If there is not enough money in the account to complete the transaction, output the current bank balance.

- Example - Successful Transaction
Input:  
30 120.00  

Output:  
89.50  
Example - Incorrect Withdrawal Amount (not multiple of 5)  
Input:  
42 120.00  

Output:  
120.00  
Example - Insufficient Funds  
Input:  
300 120.00  

Output:  
120.00  

# 2 Enormous Input Test

- The purpose of this problem is to verify whether the method you are using to read input data is sufficiently fast to handle problems branded with the enormous Input/Output warning. You are expected to be able to process at least 2.5MB of input data per second at runtime.

- Input
The input begins with two positive integers n k (n, k<=107). The next n lines of input contain one positive integer ti, not greater than 109, each.

- Output
Write a single integer to output, denoting how many integers ti are divisible by k.

- Example
Input:  
7 3  
1  
51  
966369  
7  
9  
999996  
11  

Output:  
4  

# 3 Equal Coins 
Chef has X coins worth 1 rupee each and Y coins worth 2 rupees each. He wants to distribute all of these X+Y coins to his two sons so that the total value of coins received by each of them is the same. Find out whether Chef will be able to do so.

Input Format
The first line of input contains a single integer T, denoting the number of testcases. The description of T test cases follows.
Each test case consists of a single line of input containing two space-separated integers X and Y.
Output Format
For each test case, print "YES" (without quotes) if Chef can distribute all the coins equally and "NO" otherwise. You may print each character of the string in uppercase or lowercase (for example, the strings "yEs", "yes", "Yes" and "YES" will all be treated as identical).

### Constraints
1≤T≤10^3  
0≤X,Y≤10^8  
X+Y>0  
### Subtasks
Subtask 1 (100 points): Original constraints
Sample Input 1 
4
2 2
1 3
4 0
1 10
Sample Output 1 
YES
NO
YES
NO
Explanation
Test case 1: Chef gives each of his sons 1 coin worth one rupee and 1 coin worth two rupees.

Test case 3: Chef gives each of his sons 2 coins worth one rupee.

# 4 Jumping in the hills

> There are N hills in a row numbered 1 through N from left to right. Each hill has a height; for each valid i, the height of the i-th hill is Hi. Chef is initially on the leftmost hill (hill number 1). He can make an arbitrary number of jumps (including zero) as long as the following conditions are satisfied:

* Chef can only jump from each hill to the next hill, i.e. from the i-th hill, he can jump to the i+1-th hill (if it exists).
* It's always possible to jump to a hill with the same height as the current hill.
* It's possible to jump to a taller hill if it's higher than the current hill by no more than U.
* It's possible to jump to a lower hill if it's lower than the current hill by no more than D.
* Chef can use a parachute and jump to a lower hill regardless of its height (as long as it's lower than the current hill). This jump can only be performed at most once.
* Chef would like to move as far right as possible. Determine the index of the rightmost hill Chef can reach.

### Input
The first line of the input contains a single integer T denoting the number of test cases. The description of T test cases follows.
The first line of each test case contains three space-separated integers N, U and D.
The second line contains N space-separated integers H1, H2, ..., HN.
Output
For each test case, print a single line containing one integer — the index of the rightmost reachable hill.

### Constraints
1 ≤ T ≤ 100
1 ≤ N ≤ 100
1 ≤ U, D ≤ 1,000,000
1 ≤ Hi ≤ 1,000,000 for each valid i
Subtasks
Subtask #1 (100 points): original constraints

Sample Input 1 
3  
5 3 2  
2 5 2 6 3  
5 2 3  
4 4 4 4 4  
5 2 7  
1 4 3 2 1  
Sample Output 1 
3  
5  
1  
Explanation  
Example case 1: Chef can jump to second hill because it's higher by no more than U=3 than first hill, to jump to third hill Chef has to use parachute because it's lower than second hill by 3 which is more than D=2, Chef can't jump to fourth hill because it's higher than third hill by 4 which is more than U=3

Example case 2: All hills are of the same height, so chef can reach the last hill with no problems.

Example case 3: Chef can't jump to second hill because it's too high for him