# Guess the Number

![The game on the left and the rules on the right](docs/cover.jpg)

The computer thinks of a number from 1 to 1000. You guess, and it tells you if you are too high or too low.

## The idea

This was one of my first web pages. I wanted a page that reacts to the player instead of only showing text, so I picked the simplest game I knew.

## How it works

1. The page picks a random number when it loads.
2. You type a guess and press **Enter** or **Check**.
3. It answers "Too high" or "Too low" and counts your tries.
4. When you find the number, it tells you how many tries you needed. You can also give up and see the answer.

## The thinking behind it

There is a small lesson inside the game. If you always guess the middle of what is left, you never need more than **10 tries**, because each guess removes half of the numbers. Programmers call this *binary search*.

## Play it

Download the repo and open `index.html` in a browser. Nothing to install.
