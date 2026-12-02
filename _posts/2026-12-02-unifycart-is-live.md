---
layout: post
title: "UnifyCart Is Live"
description: "A modern take on SunShop, as a hosted shopping cart."
tags: [php laravel ecommerce saas]
comments: false
---

[UnifyCart](https://unifycart.com) is live. It's a hosted shopping cart that Chris Talavera and I built, and you can think of it as a modern SunShop as a service. It took us about a year and a half of development, and it launched in Q3 this year.

![The UnifyCart home page](/images/unifycart/home.jpg)

## It Started With SunShop

I met Chris in 2001, around the time he was building SunShop. From 2004 to 2006 I helped build and support Turnkey Web Tools products. We talked for years about doing something bigger, but SunShop was doing well enough that we never seriously tried.

This time we did. If you've been reading the quarterly recaps, this is the shopping cart that kept coming up.

## Everything Built In

The idea is that a shop's basics should come with the platform instead of arriving as a pile of paid add-ons. There's nothing to install and nothing to host. Some of what's included:

- **Payments** through Stripe, PayPal, Authorize.Net, Square and Braintree, plus offline options like purchase orders and checks
- **Live shipping rates** from USPS, UPS, FedEx, DHL, Canada Post and Australia Post
- **Tax** by country, state and county
- **Wholesale and retail** in the same shop
- **Themes** you can edit down to the colors, sections and pages

Plans start at $29 a month with a 14 day free trial. The Starter and Growth plans add a small platform fee on card sales, and the [pricing page](https://unifycart.com/pricing) has the details.

## See It Running

![The UnifyCart demo shop, selling furniture and things for the home](/images/unifycart/demo-shop.jpg)

The [demo shop](https://demo.myunifycart.com) is a real UnifyCart store. You can browse it, add to the basket and go through checkout. For a customer's shop, take a look at [PM Press](https://pmpress.org), a book publisher running on UnifyCart.

## For Developers

Themes are plain Twig templates with no build step. There's a versioned REST API, webhooks with retries and a delivery log, and an app platform with scoped permissions. The API reference is generated from the code, so it doesn't go stale. Each shop also gets its own database, so one busy shop isn't another shop's problem.

If you want to build something, the [developer docs](https://developer.unifycart.com) are open to everyone. The marketplace is new and still has plenty of shelf space.

## Moving In

We migrate stores for free. The largest one so far took 58 minutes, orders, images and all.

## What's Next

It's a young platform and we're still shipping. Recent additions include selling on eBay, live chat, and sending shop email from your own domain. The [changelog](https://unifycart.com/changelog) has the rest.

If you run a shop, or you're an old SunShop customer, [give it a try](https://unifycart.com) and tell us what you think.
