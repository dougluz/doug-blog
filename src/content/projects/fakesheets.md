---
title: Fakesheets
description: Generate test data as CSV, Excel, or JSON.
date: 2026-02-13T12:00:00Z
demoURL: https://fakesheets.vercel.app/
repoURL: https://github.com/dougluz/fakesheets
screenshot: ../../assets/projects/fakesheets.webp
video:
  src: /projects/fakesheets.mp4
  caption: Adding email and company columns, checking the preview, and exporting 10,000 rows as JSON.
---

Five rows are enough to see how a table looks. To find out how an importer handles 100,000 rows, I need a much bigger file. I built Fakesheets to make both jobs quick.

Pick the columns you need, choose English or Brazilian Portuguese, and check the first five rows. You can generate up to a million rows. Web Workers run Faker.js in the browser, so the page stays responsive while the file builds.

If a particular dataset breaks an import, the **Copy link** button comes in handy. The URL includes the column choices, export settings, and random seed, so someone else can reproduce the same data.
