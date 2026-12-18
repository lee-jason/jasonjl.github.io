---
layout: post
title: "Retrospective: Folio"
date: 2026-12-15 08:00:00
categories: projects
---

The first project I was tasked to work on was a complete site migration from the no-code [Bubble](https://bubble.io/) platform to a more robustly engineered and extendable platform. In the pre-AI world, Bubble was a service to create a fairly sophisticated web application without writing a single line of code. Site owners can create login/signup flows, forms to create data, search, chat windows, basic CRUD apps on top of structured data. Our CEO was able to test a service concept, gain a bit of traction, fundraise for money, then hire a team. The CTO wanted to move to a more traditional platform so that we can be flexible to the needs of the future. The assignment was to migrate off Bubble to React, NextJS, Django.

## The features

The site was pretty simple. At its basics, its a combination applicant tracking system + a contractor timesheet portal. The core user stories on the POC were to list, apply, search for job postings for interns, and to create and manage listings for organizations. New features we wanted to get in were features around increasing engagement, automating application processes, as well as automating the facilitation of payments to clients.

## The remake

Our CTO and I agreed to build the new platform in a stack we were already comfortable with. We already knew the pitfalls and we already knew our way around this stack. We settled on a NextJS/React front-end, Django API backend, Celery asynchronous workers, Redis caches + messaging queue, Postgres database, Terraform infra as code, on AWS services.

One bit of tech that was new to us was using NextJS for our front-end web server. Traditionally we were used to the Django app acting both as the web server serving the initial html as well as being the API data layer. This mental model is a little bit out of date as the concept of front-end web servers started to gain popularity. These front-end web frameworks take on a few responsibilities but the reason for us to use it was to handle both front-end single page application routing and component rendering, as well as taking advantage of server-side page rendering to lower the latency of getting a page rendered for the user. After an earnest try with NextJS, SSR is something I'm still not quite sure how to best utilize.

## Server-Side Rendering

I understand why SSR exists, but I wonder about whether its built in a way that's too complicated for any team to use it effectively. Effective frameworks immediately set a standard of shared understanding across the team of how to tackle reoccurring problems. The goal here is that velocity increases when entering a codebase with familiar looking code, no matter who wrote it. I think the problem around SSR is that despite how simple and straightforward it is to explain and justify, getting it configured and correct is actually quite nuanced and challenging.

SSR does not come for free. Each developer needs to make a decision as to where the server rendered page to the client rendered page boundary is. This can be variable and may need refactoring as you discover that what used to be a a server rendered section, now needs to be moved to the client to access client-only methods (hooks, pathnames, context, ...). This often lead to the boundary being pushed further and further up the page such that the only part that is server rendered is the api calls to fetch the initial set of data to render the client-side component.

The benefit of SSR rendered pages is that the generated page and the api calls on that page are cached and memoized. This is great in theory, except now you have a cache invalidation problem. This is further compounded by NextJS having incredibly obtuse caching system. It's unclear from the documentation when fetches made in the SSR context are cached and the value it uses is dependent on layers of conditions like in the same SSR request, across request, which cache config, statefully invalidated, whether a cookie was read in the request, the http method used... This makes it incredibly difficult to trace stale cache issues. Having a caching system be this nuanced, this obtuse is a time suck for each individual developer to internalize. NextJS seems to agree because in the very next version (v15) it has disabled SSR caching by default.

SSR also opens you up to a page state that is rendered but needs hydrating. Hydration is when your page is rendered as a skeleton which allows you to read content, but essentially any client-side components need to be hooked into the skeleton in order for it to function. This means things like buttons or inputs are rendered but do not respond immediately after loading an SSR page. This leads to a frustrating user experience where despite the inputs providing affordances to be clicked on, does not actually do anything when clicked. We solved this by covering the app with a loading screen for everything to be stable and hydrated, which completely negates the benefit of a faster time to first paint in the first place.

NextJS provides fancy optimizations towards rendering your server-side content. One of those ways is through parallel routes which renders two server-side routes in parallel as all server-side renderables are async. This makes sense and honestly should just come for free where NextJS should analyze the server-side renderable tree and start loading all fetch content concurrently and build the server-side renderable concurrently. Unfortunately, it does not come for free and NextJS requires you to place parallel renderable content in a very specific folder structure. If you get any of the file structure wrong, NextJS will in no way let you know how to correct it. After spending a dedicated eight hours on reading and understanding parallel routing, I was still unable to get it to work. Ultimately this might have been a personal skill issue, but when a community of NextJS developers also try to use the feature and also complain about the unclear documentation and poor debuggability of the feature then I would say it is half baked. Like all my other server-side rendering problems, just turning it in to a client-side component solved my problem and I was able to move on.

I think pursuing SSR solutions probably costs more than the problem it's trying to fix. It does not appear to be worth it.

## The search engine

Search and discoverability is a pretty important part of surfacing the clients/positions you need. We decided to index this data into Elasticsearch. Elasticsearch is tried and tested and had a lot of integrations into the Django platform itself.

We configured the core records in Elasticsearch using the django-elasticsearch-dsl. This allowed us to define what the indexed fields would be in ES compared to the corresponding Django record. This also allowed us to easily tweak the weights of each field. The ES models were configured such that if the corresponding Django model record would change, we would re-run indexing for that record in Elasicsearch. I learned a good amount of the nuances around Elasticsearch indexing and weighting configuration and was able to make pretty informed choices when to use n-grams, text, keyword, geospatial indexes as well as tweaking the weights such that the result I expected to see would rise to the top.

This ES engine powered the job listing, client, and admin dashboard user search tables.

## Match score

One thing that was arguably our secret sauce was our match score feature. While this feature may seem mysterious and impressive, it was simply a (user, job) pair fed through a very much arbitrary function that mainly measured the percentage overlap of skills and location proximity. Once pre-calculated, it became very easy to be able to sort job results for a given user by a denormalized ranking score. Inversely, it becomes just as easy to find top matching users for a given job.

The problem around generating per-user results is that there's now the possibly of n x m results of users x jobs. To get around this, we'll need to apply some pre-filtering on our n and m values to minimize the amount of pairings we need to calculate. Before go through every pair to calculate the rank, we only calculate results for active users against active listings. We further filter the list through a somewhat sophisticated query to only surface jobs with a high overlap in skills for user and job ordered by location proximity limited by job results per user. This pre-filter ensures that we only need to calculate matches that already start with a high match score instead of wasting time calculating (user, job) pairings that would result in lower match scores. At around 5000 active users against 100 jobs each, this would produce a linear amount of match score records for active users..

This score calculation was set to run on changes to new or existing job records as well as for changes to the user's profile. A periodic scheduler was also ran to expire match scores for expired jobs or non-active accounts.

## Newsletter

We wanted to increase organization engagement with the platform so we wanted to send them potential candidate updates through a weekly email newsletter. The great thing about the pre-calculated match score is that we can also use them to identify top ranking candidates for a given role. This powered both the recommended candidates list under a job listing, as well as filling in details in the newsletter. For a sampling of 3 job listings for that organization, pick the top 1 for each and render them in the newsletter. Easy.

## The data migration

Bubble does allow you to store data. You define data objects, fields, values and can even have relation links between different object types. The main problem here is that Bubble records effectively have no constraints. There's no expectation for fields to be required, no guarantee that a foreign key points to an actual record, no guarantee that values for a key are all the same type, chronically duplicated denormalized data. It is a wild west mess of Json data that kind of follows some semblance of rules but cannot be trusted to follow those rules. We ultimately needed to get this loosely defined set of data into the more rigid constrained form that our new Postgres models expected.

The plan was to create the site brand new without considering the old models, and then later once stable bring in the old data into the new models. This means there was no intention to bring over all data as it was, but only to bring data if appropriate to the new schemas. This allowed us to organize the new models without being binded by any historical constraint but to rebuild the data with a blank slate. This allowed us another chance to build the schema correctly but did require us to interpret how the old data would be moved to the new schema.

The migration flow itself was organized around features. On a high level, we would tackle categories of data rather than table by table. Categories like users and organizations, job postings and applications, contracts and hours. This framing allowed us to think about which data we cared to carry over rather than being tunnel-visioned on every table or every record.

In order for the migration to run smoothly on the day of, I spent a ton of time going through many many rehearsals. The lead up to the day of the migration was a process of identifying categories of failures then making a decision on them. I created a workflow to spin up a fresh instance, then simulate a migration from real production data to see when it'll fail. For example, users who created accounts through LinkedIn Oauth didn't have name data which were now required. Like any other category of data issues, there were many such cases where certain data types are malformed, missing, wrong type, well formed but unexpected. I make a call, move on, next. Over time the cases dwindle until you get one successful end to end migration run. Validate categories of data for the most important clients, add some monitoring and progress logs, then get ready for show time. On the day of the migration, we cross our fingers, run the script, go out for a pizza, watch it run in a screen, it wraps up, validate the data, it's all there. Practiced, perpared, no drama.

Going through this exercise is a reminder of how unconstrained data is usually probably never the answer, as in no JsonFields, no document data stores. This along with several other scenarios like this made me realize that despite looking like unconstrained data, you're most likely better off creating a schema for it then storing that.

## The End

Folio ultimately re-released except now on a platform that's more robust to changes, one click deployments, tracked data migrations, regression tests... Soon after we were able to get in admin dashboards, automated scheduling flows as well as incorporating automated client payments. Business as usual.
