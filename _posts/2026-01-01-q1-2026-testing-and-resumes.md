---
layout: post
title: "Q1 2026: Testing and a Resume Generator"
tags: [typescript testing quarterly-recap]
comments: false
---

First, a correction to the last post. I had 2025 at 699 contributions with the year not over. It finished at 1,080.

## End-to-End Tests

Much of this quarter's work on the scientific computing side went into testing. I wrote end-to-end tests for search, experiment builders, and dashboards, and did a sweep to add unit tests and fix failing ones across packages. There was also some experimentation with interactive plots and a peak analysis builder.

## Resumator

In February I started [resumator](https://github.com/amassaro/resumator), a TypeScript command line tool that builds resumes from YAML files. It can read your GitHub pull request history and have Claude draft the summaries and highlights, or tailor a resume to a job posting. Output is Markdown or PDF.

## Theming

On the e-commerce side, Unify Cart got the infrastructure for themes, continuing work that began late last year.

## By the Numbers

148 contributions, a quieter start than the end of 2025.
