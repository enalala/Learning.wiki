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

## Constraints
1≤T≤10^3  
0≤X,Y≤10^8  
X+Y>0  
## Subtasks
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