# Which inventory mistakes are worth chasing? I built an assistant to help decide

Every warehouse has two versions of the truth: what the computer says is on the shelf, and what's actually there. When someone counts and the numbers don't match, the record gets corrected. That correction is called a count adjustment.

Most adjustments are tiny, like a few screws miscounted. A few are big enough to mean a costly mistake or even theft. Someone has to go through each day's adjustments and decide which ones are worth a closer look. That's the job I built a tool for.

## The job

I started from a real job posting for an entry-level Warehouse and Logistics Analyst at Stellant Systems in Torrance, California. Part of that job is reporting on daily inventory counts and looking into the ones that don't add up. So the question my tool answers is simple:

> Which of today's count adjustments do I need to investigate, and why?

## The data

A company's inventory records are private, so I used the closest public match I could find: the City of Mesa, Arizona, which publishes its warehouse count adjustments online. That gave me 642 real adjustments from 2012 to 2024.

Most of them are small. The typical one is about $88. I set the line at $500, which flags about 1 in 4 adjustments for a closer look.

## What I built

There are two parts, and both run on Amazon's cloud.

**A morning report that runs on its own.** Every day at 6 AM, it sorts a day's adjustments into "investigate" or "ignore" and gives a short reason for each. Since Mesa's data is historical, it replays one real day, May 21, 2024, and flags the two tire adjustments over $500. No one has to press a button.

**A question box.** An analyst can ask follow-up questions in plain English, like "How many times was this tire adjusted?" Behind it is an AI assistant that can do exactly one thing: search the adjustment records. It decides what to look up, then answers using the records it found.

I gave it a few limits on purpose. It can only read the data, never change it. It refuses things that aren't its call, like approving a write-off. It stops after five steps so it can't run up a bill, and it sits behind a password. Each question costs about a fifth of a cent.

## Where it got things wrong

Watching it fail taught me the most.

In one test, I asked whether a gas meter part had lost money. The records show a $740,249 loss, the biggest in the whole dataset, but the same day there's a matching gain that cancels it out. The real answer is "no," and the obvious answer is wrong.

In another test, the assistant searched for an item number without a space in it. The data stores it with a space, so it found nothing and confidently said the item had no records at all. The fix was in my code, not the AI: now the search works either way.

And once, an answer passed my automatic check even though some of its details were wrong. I only caught it because I read the answer myself. That stuck with me: passing a test isn't the same as being right.

## How I know it works

I wrote 10 test questions, and figured out each answer straight from the data with a short program instead of asking an AI. They include the traps above and two requests the assistant should turn down: approving a write-off, and an off-topic question. I kept every result, failures included. The final runs passed all 10, including on a fresh copy of the project, the way a grader would run it.

## What it can't do

It can tell you whether to investigate, but not why a count was off. The data doesn't record a cause, so it can't tell theft from a simple miscount. And it runs on a city's public records, not a real company's. Pointing it at Stellant's own data would be the real test.

## What I learned

I used to think an inventory analyst mostly read reports. Now I think the real skill is judgment: knowing which mismatches matter, spotting when two adjustments cancel out, and not trusting a number until you know where it came from. That turned out to be exactly what I had to do with my own assistant, too.

*Built for ISBA 4775 at Loyola Marymount University. The code lives in a private GitHub repository. Data: City of Mesa, AZ Open Data.*
