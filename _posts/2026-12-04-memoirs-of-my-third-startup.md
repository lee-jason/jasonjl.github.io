---
layout: post
title: "Memoirs of my third startup in Silicon Valley"
date: 2026-12-04 08:00:00
description: "A brief recollection of how I got here and what I learned"
categories: work, about me
---

I was out of work for a while, six months. I was looking for work, six months. The job market was, slow.

A friend clued me into a new opportunity, it honestly did not seem up my alley. The way he described it, it seemed like an experimental hack factory, a shop that is focused on churning out product ideas for other founders to come in and take over. At the time I was looking for something more stable, something less 'seed'y. Unfortunately my job hunt was running long and the new mortgage was oppressive and so I was running out of options.

## Triple the projects, triple the vibes

There were three core projects in the org. Every project had their split of problems to solve. They were all vibe coded which gave me a lot of insight in how far vibe coding can take a product.

### Furniture Finder

One project revolved around making it easier to shop for furniture by imagining it into your living space. This project involved tying together 3d rendering technologies, generative AI for 3D models, image editing models, to create a new way to imagine furniture in your living space before you commit to purchasing it. The entire thing was vibe coded by a product manager, data scientist, and a software engineer.

The core challenge here for me is getting the product to a productionized state. That means reliable deployment pipelines, reliable uptime, baseline security, and safety measures against catastrophic loss.

I big part of understanding a domain is experiencing the extremes. In this case, I feel that I experienced the extreme of vibe driven development from people who are not web application engineers. Best practices around stateless infrastructure, data backups, restful apis, front-end frameworks, synced / backwards compatible data migrations, none of that considered. Infrastructure were pets, data backups nonexistant, database reads through a json file, raw javascript, no deployment runbook, no regression tests, data buckets are public, web server is Github pages...

Despite the scrappyness, I was incredibly impressed with good the end user experience was. The 3d renderer was incredibly performant. No post-load network requests since database was loaded up front. No overly bloated Next.js framework handling navigation and re-renders. This resulted in an incredibly snappy experience, something I cannot say for traditional web applications built on industry standard frameworks (Next.js, React, ...). To me, this bespoke solution is a tradeoff. Performance improvements are often bespoke solutions to a bespoke problem. This is good in addressing issues individually but bad in dealing with problems collectively. This makes every solution targeted when it may be better suited to solve these problems collectively, something frameworks seek to solve.

It's hard to know how much humans will need to understand their codebase but for now I believe it's still preferable to stick to industry standard practices. These are industry practices because the same problems show up in every application. Things like routing, rendering, api interfaces, databases are all solutions to repeatable problems. Having a shared understanding of the common solutions make it easy to transfer ideas to working in a team that reach the same conclusions. At this moment, I believe shared understanding of industry standard practices make those practices worth adopting despite it not necessarily being the exact 'best' targeted solution for the problem.

### Yeah I like Fitness. Fit'n'this whole pizza in my mouth.

Another project was working on a way to tap into the casual fitness space by filling a void around resistance training gamification efforts. The space is already crowded with various cardio focused fitness games, but no real engaging games around weight training, something arguably as important as cardio health.

I have a personal interest in fitness, games, and motivation so this project was right up my alley.

Most of the initial prototypes for the team were neither games or effective exercises so for the first time in my career I really felt I had a lot of opportunities to contribute well backed ideas in the product direction sense. I shared a lot of thoughts to the team about why the most straightforward approach to recreating existing games and wrapping it around a motion detecting camera controller has been done and has been found to be generally unfun. I advised them to break out of their rabbit holes around trying to pursue action or timing based games and settle on game designs that focus more on decision making and execution.

Another core idea I shared is that games have a shelf life, even the best game experiences are expected to have an end or have end of life support. Having a compelling one-time experience is not a sustainable way for users to adopt and manage sustainable fitness goals. Users beginning or restarting their fitness journey ultimately need a lesson about long term goal setting and fulfillment. Our games would serve as the entry point, the platform and goal tracker would make that sticky.

The team set off in making game prototypes with short, medium, and long term fitness goals as the user plays the games. The games are more fun than before but I do believe that prototyping games is almost secondary to prototyping motivation strategies.

### Generative Movie Studio

And finally the primary project I was on, a generative AI film making tool. Generative video models were just popping on scene and film studios were starting to incorporate the technology in their production stack. There is an opportunity here for new workflows to be made to easily generate characters, locations, scenes, scripts, and shots on your generative film from start to end.

This tool had a ton of model integrations and a ton of ways to use it. Its effectively an AI model gateway, MCP server, AI Agent all wrapped in one. It's core offering were workflow enhancements to generate, tweak, and collaborate with other filmmakers. Some problems to solve here is creating another normalization layer on top of multiple providers and creating an intuitive workflow for easy generation and editing.

We had 2 experienced web app engineers building the app and a handful of contractors. I made it a point to make sure that the code base remains simple. This means no premature or duplicated abstractions, limiting transformation of core schema shapes, consistent implementation of api endpoint patterns, sticking to defined patterns across the board... It's hard to know whether this investment into keeping code quality high was worth it.

The good thing about patterns is that its much easier now for engineers to follow. Historically, getting a team of engineers to follow existing patterns required defining eng style guides, design docs, educating, but now information sharing isn't even entirely necessary anymore now that everyone's agent's go through AGENTS.md. Engineers naturally align themselves towards systems without them even knowing. In some ways, this makes the code base more consistent than human driven development. New patterns don't necessarily need to be communicated but just implemented and documented for other agents to adopt.

With the rest of my team being non full-stack developers, decisions were often defaulted to me. This put me in a position to have a large amount of influence on how the product was shaped. While my peers felt empowered by their agents, I felt empowered by my peers. I would communicate ideas I want to pursue and my peers would be able to take those ideas and run with it. I review their prs to clean up discovered issues and we merge it and move on. Being in this position within a high trust team felt empowering. It really made me rethink how much trust I gave to my peers and how much more trust I need to give them to allow them to do their best work. I learned to lower my barrier of acceptability from an needlessly high bar to one more lowered, not because I stopped caring about the quality of the code, but because I started caring more about the quality of life of my teammates. I ultimately wanted my team to feel like they had the agency to make changes with any roadblocks being cleared out of the way to do so, including from myself.

## Five stages of grief

Overtime, a few papercuts were starting to show. Pull requests were cheap, reviews were piling up. Human judgement now became the bottleneck. This lead to a situation where either humans dedicate time and effort to clear the backlog of reviews, or they lower their quality of scrutiny to increase the rate of reviews. The team started to fall into the allure of choosing the easier way out. With the incentives of merging down code and clearing the review backlog being so strong, no one was willing to voice opposition to the decrease in attention when performing reviews. This is the trade off the team took.

Engineers started to submit prs without adding any input other than the ticket details. This carelessness places the onus of blocking bad decisions made by the AI on the reviewer. As stated, reviews were getting more lax which meant that the total amount of thought placed on the code reduced on both ends, the original 'developer' as well as the reviewer.

There was one ticket that described a feature to place labels next to model names describing which one is 'fast' vs 'fastest' with an attached mock on where the labels should go. This resulted in a PR that defined a new harness to evaluate p95 execution rate of all the models that would be ran on a nightly schedule such that the label can be dynamically updated given the benchmarked and stored data. This is so clearly an extreme misinterpretation of the original ask that a human would never mistake.

Product and non-web application engineers started to submit prs. Considering that product members have no personal experience in writing quality code, the input that they provide the agent in writing the PR around code design is useless. Once again, the first person who has any real insight into how the feature should be built would be the reviewing engineer. We already accepted prs being built with no human intervention, now we just expanded the scope of who's allowed to submit PRs with no real insight. The reviews were not given the attention that they required.

Despite the degredation of code reviews, the lax human review process was still not fast enough. The team ultimately decided that they were being blocked on waiting for a human reviewer for their PRs, and wanted to become unblocked with an AI reviewer that would be tireless, immediate, and always available.

## Slop Driven Development

I'm honestly unsure of whether this is actually harmful in the long term, or if Slop Driven Development is really the future we need to accept. It's hard to detangle whether slop written by a machine is worse than slop written by a human. I used to believe that every pr needs to pass through human review but now I'm wondering if it's sustainable to allow entirely machine generated and reviewed code to make it to main with the trust that future architectural reviews will iron out the surgical slop.

As pro-Human as I am, I see an argument that Slop Driven Development may just be better than Human Driven Development in terms of velocity and quality. Assuming Slop can be written at a rate of 5prs a day with an correctness rate of 99%, while human written code can be released at a rate of 0.5prs a day at a correctness rate of 95%, over the course of a month the AI slop released 150prs and degraded the code quality down to 22% (.99^150).

Compare that to the human which releases 15prs a month with an overall code quality of 46% (.95^15). If we want Slop quality to be on par with Human quality, then we can tweak the velocity rate, (.99^x = .46; x = ln(.46) / ln(.99); x = ~77) where 2.5 Slop prs a day would be on par with the human output in terms of quality, while still being 2 whole prs a day faster.

As much as I hate to acknowledge it, Slop coding only appears noticeably worse, only because its velocity is so high which leads to a faster degredation of the code base which makes it look worse on the surface. But I believe when adopted with some restraint, it can be both sustainable and faster than an overly cautious review flow.

### Seeing product misses in real time

I heard the difficulty around product planning being described as aiming at a moving target that's 3 months in the future. Now that features get shipped in a week, we no longer have to wait a whole quarter to validate our idea. Accelerated development cycles allow for more shots on target, but now with more targets being cleared we now require more targets. Prioritization becomes less important as the target backlogs drain quicker than we can fill it. New targets are hastily drawn as arrows continue to hit at a furious pace.

Bad product ideas now have no where to hide. It is becoming faster to validate a bad idea in production. This places a brighter spotlight on product teams to focus on truly understanding customer needs and ideating a solution that hits. Product's primary job should be setting the target and doing it thoughtfully. This is a full time job. Any time Product spends firing the arrows is an abdication of Product's duties. The most impactful thing they can do is to set accurate targets.

### Have your problem be personal

It was apparent that nobody on our team had any understanding or association or experience in the problem we were trying to solve. In this case, it was an attempt to disrupt the film industry, disrupt the consumer fitness industry, disrupt the furniture industry. What we lacked in industry or domain knowledge we had the hubris to make up for it.

I believe customer interviews can get you so far, but as we know, customers are not good at telling you what they want. You can present a POC in front of them and they will tell you they like it. They will tell you they'll use it. But when a tool requires more work to learn and adopt, then it's not going to be a very useful tool at all.

## Onwards?

It's getting harder to control where my career is leading me. AI is destroying half of the value I bring which I can describe in two categories, thinking about how to build the data plumbing and building the data plumbing. Now most of my value is around thinking about data plumbing while half of my value-add can be done by, well mostly anyone with tokens.

To those who say coding was never the hard part are delusional and probably haven't written a feature in years. Coding is hard. Thinking about coding is also hard. Writing the magic words in the correct order is hard. Writing the magic words so that other people can read and modify them is hard. To spend most of your career diligently practicing, studying, researching, debugging, then having that skill be completely useless overnight is and existential crisis.

To have your entire career, your entire life, shifted due to circumstances outside of your control makes me feel incredibly powerless. If I choose to stay in software then I'm choosing to have my means of living be decided by a handful of tech oligarchs. I guess in a way its poetic. To work in an industry whose focus is to disrupt other industries, ultimately to have the lens turned back on me to disrupt my own.
