---
title: Why does a random walk spread out?
description: After 100 tosses of a fair coin, how far from home would you expect a walker to be?
categories: [lessons-in-maths]
---

Stand on zero on a number line and toss a fair coin. Heads takes you one step to the right, tails one step to the left. After 100 independent tosses, would ten steps from home be a surprise?

## Try two tosses first

There are four equally likely walks. Heads–heads lands on 2, tails–tails lands on −2, and the two mixed pairs bring you home. The average **position** is zero. The average **distance from home** is one step, because the four distances are 2, 2, 0 and 0.

That distinction matters. If two walkers are on opposite sides of town, their average position can be your doorstep even when neither of them is there.

## What one more toss does

There is a convenient way to measure the spread. Square each walker's position before taking the average. A walker two steps to the left and a walker two steps to the right now both contribute four.

Suppose you are standing at 3. On your next toss you land at 2 or 4. Your squared position starts at 9, and the two possible new squares are 4 and 16. Their average is 10. From any position $$x$$, the average of the next two possible squares is one more than the current square.

$$
\frac{(x-1)^2 + (x+1)^2}{2} = x^2 + 1.
$$

Every toss adds exactly one to the average squared position. You started at zero, so after 100 tosses the average square is 100. Taking its square root puts the answer back in steps. This gives a **root mean square distance** of 10 steps. Ten steps from home is quite an ordinary scale for this walk.

If you average the distances directly, you get a slightly smaller answer. For 100 tosses it is about **7.96 steps**. You can calculate it by grouping walks by their number of heads. A walk with 54 heads and 46 tails, for example, finishes 8 steps from home. Multiply each group's distance by the chance of landing in that group, then add up the results. Squaring first gives the more distant walkers extra weight, which explains the difference.

## A question to take away

How many tosses would give a root mean square distance of 20 steps? After $$n$$ tosses the average square is $$n$$, so the root mean square distance is $$\sqrt{n}$$. To double the spread from 10 steps to 20, you need **400 tosses**. That square-root relationship is what makes a random walk spread out so slowly.
