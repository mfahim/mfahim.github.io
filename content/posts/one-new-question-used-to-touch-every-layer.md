---
title: "One new question used to touch every layer"
date: 2021-03-25
draft: true
tags: ["architecture"]
summary: "How we moved the questions on our regulated forms out of the web code and into data, and the catch that came with it."
---

Our 2019 developer guide for adding a new form starts with this sentence:

> You will need to essentially modify the entire stack when adding support for a new form.

It wasn't exaggerating.

The platform is built around regulated forms, and the same yes/no question can appear on eight of them under five different field names. The web app mapped that one question to all eight by hand.

So a new form meant new rows in the database, a PDF template, a print layout, a gateway restart, and then the mapping work in the web code. That last step was most of the effort.

Late last year we moved the questions out of the web code. The wording, the order, the help text and many of the validation rules now live in a hosted table tool that non-developers can edit. The gateway reads that table and serves it. The web app draws whatever questions it is given.

A wording change stopped being a release. I think, that alone paid for the work.

The catch came quickly. Our forms now depended on somebody else's service at runtime.

This needs to be refined.[? Was there an incident, or did we see it coming? One sentence on that goes here.]

So this month we made the gateway cache the questions at build time and refresh them in the background. A slow or missing answer from the tool doesn't stop a user anymore.

The backend side is still manual. Each form has a schema and a print layout stored as database rows, and we change those with hand-written SQL scripts.

That one is for another day.

[? Numbers would help: how many forms and questions, and how long a wording change took before and after.]
