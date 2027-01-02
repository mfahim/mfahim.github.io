---
title: "Running API v1 and v2 Side by Side Cost More Than The initial Estimate"
date: 2024-07-29
draft: true
tags: ["architecture", "api", "decisions"]
summary: "We created API V2 for a new sign-in model so partners would not break, estimating US$700 a month in extra running costs. V2 went live in March and v1 is still running, so maintaining both versions, branches, patches, and a shared database costs far more attention."
---

In early 2023, our decision register had this line:

> Can we version the APIs and create a new set of APIs?

The answer was yes. That yes turned out to be more expensive than the estimate.

We needed it because we were changing how people sign in. In the old model, each account had its own username and password. A person with several accounts had to log out and log back in to switch. In the new model, there is one login, and our identity service works out which accounts and roles that person holds.

A change like that breaks every client. Other companies integrate their software with our API, so we could not break them on our schedule.

So we put a second copy of the REST API and the GraphQL gateway next to the first one. Same cluster, same database. Traffic is split by the path.

The estimate for the extra running cost was about US$700 a month across four environments.

The plan was a hard cutover for partners, with a couple of months' notice. Supporting both sign-in methods side by side was written down as "not recommended".

What happened? v2 went live in March, and the two versions now run side by side. The plan is to switch v1 off sometime in the next two years.

The US$700 was the small part. The bigger cost is maintaining v1 while new business requirements keep coming. Security patches and platform upgrades every two years also have to be included.

We kept v2 on its own branches, so every day-to-day fix has to be merged twice. Fortunately, we have two sets of pipelines and two completely different routes, so debugging and maintenance at the infrastructure level are not that complicated.

The painful part is the shared database. One database with two writers means every schema change has to be safe for code we would rather not change.

The estimate covered servers. It did not cover attention.

I wonder if a harder push on the cutover date would have been cheaper for everybody.