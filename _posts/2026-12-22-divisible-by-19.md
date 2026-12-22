---
title: "Can Positive Integers Consisting Only of 1s or 0s Like 111...1 and 100...1 Be Divisible by 19?"
excerpt: "Exploring whether two special positive integers — 111...1 and 100...1 — can be divisible by 19, using the classic doubling-and-adding divisibility test."
date: 2026-12-22
collection: posts
tags:
  - math
  - number theory
---

We all know a simple method to judge whether a positive integer is divisible by 19: multiply the last digit of the number by 2, then add it to the remaining number after removing the last digit. If the sum is divisible by 19, then the original number is divisible by 19. If the sum is still a large number and hard to judge, you can repeat the same operation until you get a small number that is easy to judge.

I was interested in whether two types of positive integers containing only 1s or 0s, namely 111...1 and 100...1, are divisible by 19. Following the above method, I found two numbers that can be divided by 19: one is a positive integer *a* with 18 1s, and the other is a positive integer *b* which has 1s at the first and last digits and 8 0s in the middle, as shown in the table below.

| Operation No. | Positive integer *a* consisting only of 1s | Positive integer *b* with 1s at the first and last digits and 0s in the middle |
|---|---|---|
| 0 | 111,111,111,111,111,111 | 1,000,000,001 |
| 1 | 11,111,111,111,111,113 | 100,000,002 |
| 2 | 1,111,111,111,111,117 | 10,000,004 |
| 3 | 111,111,111,111,125 | 1,000,008 |
| 4 | 11,111,111,111,122 | 100,016 |
| 5 | 1,111,111,111,116 | 10,013 |
| 6 | 111,111,111,123 | 1,007 |
| 7 | 11,111,111,118 | 114 |
| 8 | 1,111,111,127 | **19** |
| 9 | 111,111,126 | - |
| 10 | 11,111,124 | - |
| 11 | 1,111,120 | - |
| 12 | 111,112 | - |
| 13 | 11,115 | - |
| 14 | 1,121 | - |
| 15 | 114 | - |
| 16 | **19** | - |

From the results in the table, after 16 operations on number *a*, we get 19, which is obviously divisible by 19, so number *a* is also divisible by 19. After 8 operations on number *b*, we also get 19, so number *b* is also divisible by 19.

It is worth mentioning that since number *a* = 111,111,111 × 1,000,000,001 = 111,111,111 × number *b*, we can also conclude that number *a* is divisible by 19.
