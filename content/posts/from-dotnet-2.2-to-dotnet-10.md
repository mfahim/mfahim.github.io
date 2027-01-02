---
title: "From .NET 2.2 to .NET 10: One Platform, Five Upgrades"
date: 2026-09-22
draft: true
tags: ["dotnet", "upgrades", "maintenance"]
summary: "We upgraded our .NET services five times, from 2.2 to 10. The latest upgrade merged seven weeks early, helped by a visible end-of-support date and AI agents doing much of the work."
---

One platform, five .NET upgrades. I put the dates in a table and didn't love what I saw.

| Upgrade | When we did it | Support for the old version ended |
| --- | --- | --- |
| 2.2 to 3.1 | December 2019 | December 2019 |
| 3.1 to 5 | December 2020 to February 2021 | December 2022 |
| 5 to 6 | April 2023 | May 2022 |
| 6 to 8 | October 2025 | November 2024 |
| 8 to 10 | September 2026 | November 2026 |

Twice, we ran on an unsupported version for some months. The last one we merged today, seven weeks before the date.

A few things I noticed while filling in the table.

## The .NET 5 detour

When we started maintaining this product in 2020, we moved to .NET 5 early. It was a short-support release, with 18 months of support. We then stayed on it long after its support ended.

Since then, we only take the long-term support releases: 6, 8, and 10.

## It's never only the framework

Each upgrade pulled other things with it.

- 2021: some internal API changes to respect the domain boundaries
- 2023: a major upgrade of the search client and the GraphQL library
- 2025: a new major version of the cloud SDK
- 2026: All .net services, including some Lambda functions used as backend jobs.

## The small things lag behind

We go through our .NET services in the same order every time: smaller services first, then the more important ones.

Build images, scheduled jobs, and serverless functions each have their own runtime setting. After the .NET 8 upgrade, those took us months longer than the services.

So what changed between late and early?

My guess: the date. For this upgrade, the end of support was a line in a plan the business had seen. This time, AI agents also proposed and implemented the upgrades for us. Hopefully, this burden will get a lot easier in the coming years.

Hope it helps somebody who is looking at their own table.