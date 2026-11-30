---
name: shopify-product-launch
description: "Launch a product end to end from one request: create or ready the product in Shopify, make a launch discount code, then announce it on every network with tracked links and a comment-to-DM funnel. Use when the user says launch my new product, drop day, promote this product, or set up a sale on Shopify."
metadata:
  version: "1"
  group: "Posty"
  title: "Shopify Product Launch"
  beta: "true"
---

# Shopify Product Launch

Store, discount and posts in one go, with every click tracked.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The product

`shopify_get_store` (connected? `get_connect_link` `shopify` with the store address). `shopify_list_products` to find
it, or `shopify_create_product` with title, description, price, images and stock. `shopify_set_product_status` to
make it active when the user says go.

## 2. The discount

`shopify_create_discount`: a launch code (e.g. LAUNCH15, a percentage, an end date). Confirm the amount with the user.

## 3. The link

The product page as a tracked link (`links_create`), with a tag per place it goes (`?s=ig`, `?s=tt`, `?s=dm`).

## 4. The posts

Draft a launch post per network in the brand voice (`smarty_get`): what it is, why now, the code, the link (caption
on Facebook and LinkedIn, `first_comment` on Instagram). A comment-to-DM funnel ("comment LAUNCH for the link") with
`create_automation`. Schedule with `schedule-post`, or `post-everywhere` for a video.

## 5. After

`links_stats` for clicks by network, `shopify_list_discounts` for code use, and turn the code off on the end date
(`shopify_set_discount_state`).
