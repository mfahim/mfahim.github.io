---
title: "AWS Account Migration: Two Hours to Migrate, Five Hours to Confirm."
date: 2021-10-26
draft: true
tags: ["infrastructure", "aws", "migration"]
summary: "Our AWS migration pipeline finished in two hours, but confirming the site took five more. Certificates, access, and unclear ownership caused the delay, and we moved to AWS CDK a few weeks later."
---

Last month, we moved the platform from one 【entity-AWS¦canonical_name=AWS】 account to new cloud accounts managed with 【entity-AWS¦canonical_name=AWS】 Control Tower. This lets DevOps control who can access which resource in which environment.

The migration pipeline finished at about 7:40 pm, two hours after it started. But the site was only confirmed as working about five hours later.

Nothing was wrong with the servers.

Three smaller things held us up:

- A certificate covered only one level of subdomain
- The content delivery network accepted only one certificate
- A storage bucket name we needed was stuck in a deletion queue

Access was the other problem. Our DevOps team was very careful about giving developers access in the 【entity-AWS¦canonical_name=AWS】 environments. They were worried that changes made by hand would create drift between environments.

That concern made sense, but on migration night it slowed us down. The developers doing the migration had no console access to look at any of it. That was one of the reasons for the delay.

We had one small issue after the migration. The next morning, there was another one. A PDF in production came out with a "TEST ONLY" watermark because one environment variable was missing. We fixed it in 20 minutes.

Ownership was also unclear. Three parties were involved, and it was not always clear who owned which task. Under the new DevOps rules, engineers could only work through a pipeline, and the pipeline had timeouts.

We also noticed that getting permissions could take a long time. There was red tape, and everyone had to be told. I was worried this would slow down delivery, so I raised it with management in my 1-1.

A few weeks later, we started defining our infrastructure as code with the 【entity-AWS¦canonical_name=AWS】 CDK. It began as one stack. Eleven days later, it was split into several stacks.

Our DevOps team chose CDK because our infrastructure is only on 【entity-AWS¦canonical_name=AWS】, and CDK has reusable patterns. They can write building blocks and share them through our normal package tooling.

Each party did their part that night. The five hours went into the gaps between the parts.

Has your first migration night gone better than ours? :)