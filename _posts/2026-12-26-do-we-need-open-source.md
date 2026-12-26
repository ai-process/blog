---
layout: post
title: "Do we even need open source? I can vibe-code everything!"
date: 2026-12-26 07:00:00 +0000
reading_time: 5
tags:
  - opinion
  - open-source
  - vibe-coding
  - build-vs-buy
description: "Writing code is cheap now. Owning it isn't. Where situated software ends, why nobody vibe-codes their own Postgres, and four questions to ask before you write your own."
---

![Writing code is cheap. Owning it isn't.](/assets/posts/do-we-need-open-source/cover-en.jpg)

"Do we even need open source? I can vibe-code everything!"

A friend who builds small projects asked me this, and I now hear the question all the time. Why
pull in someone else's library or service when you can vibe-code your own in an evening? Exactly
for your task, without features you don't need, without someone else's documentation and someone
else's bugs.

It's a fair question, and "because that's how it's done" is not an answer. Here is a longer one,
from my own projects.

---

## First, where they are right

In 2004 Clay Shirky wrote an essay called
[Situated Software](https://web.archive.org/web/20040411202042/http://www.shirky.com/writings/situated_software.html),
about programs built for a specific group of people at a specific moment: a student service for
thirty people that doesn't scale, doesn't generalise and isn't meant to. Back then such software
was the exception, because writing code was expensive.

Now code is almost free. A bot for the family chat, a script that sorts your bank statements into
categories, an internal admin page with three tables, a landing page for one campaign: AI writes
all of these in an hour, and they work. Reaching for a framework, a subscription SaaS or an
"enterprise solution" here is like driving a truck to buy bread.

Situated software is real and good. I write some every week.

## Where it stops working

Take Postgres. Can you vibe-code a data store? Of course. Ask a model for a file-based key-value
store with an index and transactions, and in an hour you have code that passes its tests.

Nobody sane would replace Postgres with it. Not because of the number of lines. Postgres has been
in development since 1986, and its value is not the code but everything it already accounts for:

* what happens when power goes out in the middle of a write;
* what happens when the disk says "written" and it wasn't;
* what happens when two queries change the same row at once;
* what happens at the ten-millionth row, not the tenth;
* how to upgrade to a new version without losing data.

Each of these is someone's lost database, an issue in a tracker and a fix. A model writes the
happy path, because the happy path is what the task shows. Rare failures don't show up in the
task. They show up over time and under load. You can't generate accumulated experience of
failure.

Hence the first conclusion: **writing code is cheap now, but owning it is as expensive as ever.**
Vibe-coding brought the price of the first version close to zero and barely changed the price of
the hundredth.

## My story: how home-grown code became a service

In one of my projects I needed to call an LLM. At first it was a single OpenAI call right in the
code, and the situated approach was perfect: ten lines, it works.

Then the usual things happened:

* the vendor went down, so I needed a second vendor and a way to switch;
* the vendor returned 429, so I needed to decide whether to wait or go elsewhere;
* costs grew, so I needed to know what each feature spends and to cap it;
* a new model came out, so I had to change it in several places without breaking prompts;
* some tasks were easy and others hard, so they needed different models;
* vendor keys spread across configs, so they needed one home.

Each item on its own is easy to vibe-code. Together they turned into a subsystem that lived inside
the product, got in its way and needed more attention than the product itself.

Two signs told me it was time to move it out. First, I was writing the same code in every service
that needed an LLM. Choosing a model by effort, a cost registry and caching were needed
everywhere, and everywhere I copied them. Second, I no longer knew which of my ten services had
the Gemini key and which had the OpenAI one.

So I moved it into a separate service. When I started another project, the service fit there as
is, with no changes. Situated code became shared code when the task stopped being situated: the
same recurring problems showed up in different places.

## When to vibe-code and when to take something ready-made

I boiled it down to four questions.

1. **What does a failure cost?** If a bot for your friends breaks, you'll live. If payments,
   customer data or keys get lost, you won't.
2. **Does the world around the task change without you?** A script for your own statements lives
   for years. An integration with external APIs breaks every time the vendor changes something,
   and someone has to fix it.
3. **Will anyone besides you use it?** You can keep your own software in your head. Other people
   need documentation, compatibility and predictable errors.
4. **Is the task a one-off, or does it repeat?** If you're writing the same thing for the second
   time in another project, it is no longer situated software. It's a library or a service that
   hasn't been packaged yet.

If the answers are "cheap, no, no, one-off", vibe-code it and don't think twice. If at least two
answers are different, check whether something ready-made exists.

## The unexpected effect: AI makes good components more valuable

I don't think vibe-coding kills ready-made software. If anything, it makes the good pieces more
valuable.

Models write code *on top of* Postgres, Redis, S3 and stable APIs very well: they have seen
millions of examples, the documentation is known, the behaviour is predictable. They are bad at
writing Postgres, Redis and S3 themselves. The more code gets generated, the more it matters that
there is a reliable, boring foundation underneath to attach that code to.

Situated software is glue, and glue doesn't hold without the things it joins.

## Where my own line ended up

The service from my story became
[Keystone. The Model Switchboard. (KTMS)](https://github.com/ai-process/ktms), an open-source LLM
gateway under Apache 2.0. Its [README](https://github.com/ai-process/ktms/blob/main/README.md)
covers what it does. This post isn't about Keystone, though, but about the moment to stop writing
your own.

---

I'm sure many people draw the line somewhere else. What did you vibe-code instead of a ready-made
solution and never look back? What did you vibe-code and regret? Where is the line for you?
