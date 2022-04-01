# RWPMS - A Minecraft Performance Metric made by Nyxw

## Why is a metric needed?
For many years, Minecraft performance was only measured by FPS. More specifically, Average FPS. Unfortunately, Average FPS doesn't tell the whole story. After all, you may have an Average FPS of 300, but constantly having lag spikes, **dipping to 50FPS or less!**. Average FPS doesn't account for stability, and it is numeric. Meaning if a client decides to reduce the chunk loading a lot, their players won't be able to see far, but the FPS will go up. **This has happened! And it sucks** 

Not only does Average FPS no count for stability, but it doesn't count for Chunk loading speeds, efficiency(memory usage) or game loading times! **This is where RWPMS comes into play**

## What is RWPMS
RWPMS is a acronym for **Real World Performance Metric System** and it aims to fix the measurement of performance. Instead of relying simply on Average FPS, it takes into acount:

* Framerates (Avg, 1% Lows, 0.1& Lows)
* Chunk Loading Speed
* Game Loading Times
* Memory Allocation

It's safe to say, it's way more accurate.

## How does it work

The way every version works, including the calculations, will be on the pages for each version. This is because, depending on what version you use, the calculations and scoring will be way different from each other.

What I can say though, is that this, is nothing more, **than a Google Spreadsheet**.... What, you think I am kidding? I am not. You can download the version you want on the documentation page of that version, you alter some values and **BOOM!** You get the score, and a chart :D

This is how it looks like [Z1B - Note the final results there are just examples. Don't take them serious]:

![RWPMS Z1B](https://i.imgur.com/AIMq0Ac.png)

* Simply put, the **Deltas**(Purple) is essentially where you put your data. You don't have to fill it all up. You only need to fill one sample completly with accurate info. 
* The **Alphas**(Blue) are the in-between. You'll notice most of the calculations that happen are exposed. This is intentional, so you can understand what is going on.
* The **Zetas**(Yellow) are the final values. Before the cut, where it takes some score out of the samples which failed to obtain a value above the average.
* The final score is presented in **Zetas**. OK, it's not actually there, but imagine it is. For example, if you get a score of 357, you have 357 Zetas