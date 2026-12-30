---
title: "Four decisions from 2019, and the bill at launch"
date: 2020-05-12
draft: true
tags: ["architecture", "decisions"]
summary: "In 2019 a team picked the middle option of three. The new platform launched in March 2020, and the first week told us what nobody had measured."
---

In February 2019, our team handed over some code that needs to be refactored quite a bit. There were three options on the table for a platform its users were not happy with.

1. Refactor the current front end.
2. Replace the front end and modify the backend.
3. Replace the front end and the backend.

The team picked option 2. I have the page where they wrote down why, and almost everything we run today comes from that one page.

[? Were you in the room in 2019, or did you inherit this? I wrote "the team" for now. Change it to "we" if you were part of it. Also check the date of this post: your first commit in these repositories is from October 2020.]

## The middle option

Other companies build their own software on top of our API. Replacing everything meant a high impact on them and (their words) "no clear migration path".

Refactoring only the front end was the cheap one. It also kept an old framework and left us nowhere to go.

So the middle one it was. The price was written down too: two backends to support for a while, and a database schema that was hard to change.

## One service instead of ten

The service layer had ten microservices. The status update from that month calls this "unnecessary" and says it "causes more failure endpoints".

They were merged into one API, and the service discovery tool went with them. I think, this was the best call of the four.

## A boring database

The data lived in Cassandra. The notes give two reasons for moving to SQL Server: "less reliance on bespoke technology" and "in-house SQL skillset".

No performance argument at all. It was about who could look after it.

## GraphQL in front of REST

A GraphQL gateway went in front of the REST API, and the new web app was built with React, TypeScript and Relay (a GraphQL client that also manages the data on the page).

The same page lists what was decided against. No server-side rendering, because of the cost and the extra complexity. No Redux, because Relay already holds the state.

## The bill

The new platform went public in March 2020. Performance problems showed up in the first week.

The team's own review was blunt. The expected volume was unknown. There was no performance testing and no load testing.

None of the root causes were in the four decisions. One action on the new screen meant many more operations on the backend. Each update to a record triggered up to 8 updates of the search index. Every request and response body was written to the logs.

The logs keep only the headers now, and responses are compressed. The search indexing took three tries in five weeks: a background task inside the API (reverted), then a job scheduler, and this week a serverless function outside the API.

So, the decisions were fine, I think. The launch still hurt, because nobody had measured.

What I value most is the page itself. A year later I can still read what was rejected and what price was accepted.

Wondering how many of the decisions we make this year will be that easy to read later.
