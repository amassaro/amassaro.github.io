---
layout: post
title: "Q3 2026: Fireworks and Elude"
tags: [rust typescript react quarterly-recap]
comments: false
---

A launch, two public projects, and a lot of installer work.

## UnifyCart Launched

After about a year and a half of development, [UnifyCart](https://unifycart.com) went live this quarter. Chris and I built it as a modern SunShop as a service, and it has [its own post](/unifycart-is-live/).

## Freedom 250

[freedom-250](https://github.com/amassaro/freedom-250) is a firework show studio in the browser. You place fireworks on a timeline and watch the show in 3D, including from a drone flyover camera.

The simulation is written in Rust and compiled to WebAssembly, with React and three.js on the front end. It's also deterministic. The same show and seed play back identically every time, and scrubbing to a point gives the same result as playing from the start. It's a long way from solving Advent of Code puzzles in Rust.

## Elude

In September I released Elude, which gives you driving directions that avoid license plate readers. It has [its own post](/elude-drive-unseen/), with screenshots.

## Installers

On the desktop application side, I worked on moving Windows to new installers and on letting content updates install without admin rights. There were also fixes to script controls and the library, and the web side moved to Node 22.

## By the Numbers

305 contributions.
