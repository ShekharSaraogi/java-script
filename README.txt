# JS-Assignment — CSE 106: Fundamentals of Web Design
Here are my JavaScript solutions for Assignment 4. I've used prompt() to grab user inputs and alert() to show the results.



q1.js: Digit Gatekeeper
How it works: Instead of checking every single number, I made the code faster by jumping straight to multiples of K. I calculate the first multiple after L and then count up by K. For each number, I just check if it contains any zeros and if the sum of its digits is a prime number.
Performance: O( 
K
R−L
​
 ×logx) — This is way quicker than a basic loop through every number.



q2.js: Roll-Seed Lock
How it works: I run the input through a transformation loop exactly three times, changing the value based on whether it’s even or odd. After the third round, I check if the number is three digits long (between 100 and 999). If it is, I pull out the middle digit using Math.floor(n/10) % 10 and see if it matches the seed.
Performance: O(1) — It runs in a fixed amount of time since it always does exactly three steps.




q3.js: Mirror Corridor
How it works: I start searching from X=0 up to 100,000 to find the smallest offset that works. For each step, I check if N+X is a palindrome by flipping the string and comparing it. I also check if it's divisible by K. If I find a match, I return it; otherwise, I return -1.
Performance: O(10 
5
 ×d) — Where d is how many digits the number has.




q4.js: Fare Calculator
How it works: This is a straightforward calculation that follows the rules in order. It starts with a base fare, adds a late-night fee, calculates a distance charge using Math.floor, and factors in the seed. Finally, I used Math.ceil(fare/5)*5 to make sure the total rounds up to the nearest 5.
Performance: O(1) — Just a few math equations.



q5.js: Skipping Numbers
How it works: I use a loop to keep a running total. I start adding numbers (m) one by one, but I skip any number that is a multiple of (seed+2). As soon as the total hits or passes N, the loop stops and gives the answer.
Performance: O(m) — The time it takes depends on how high m has to go to reach the target N.





q6.js: Contest Score Judge
How it works: I used the formula 3a+b−2c to calculate the raw score and made sure it never drops below 0. If the user answered more than 50 questions in total, I take away 10 points as a penalty. If the final score is 60 or more, they pass; otherwise, they fail.
Performance: O(1) — A very simple, instant calculation.