---
connector: true
connector_name: "themoviedb"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/themoviedb connector."
---

# Setup Guide

To use the connector you need a TMDB API Read Access Token, which is available for free after registering at The Movie Database.

## Prerequisites

- A free account at [The Movie Database](https://www.themoviedb.org/signup)

## Step 1: Create an account

Sign up for a free account at [themoviedb.org](https://www.themoviedb.org/signup) and verify your email address before proceeding.

## Step 2: Request an API key

1. Sign in to your TMDB account.
2. Navigate to **Account Settings** → **API**.
3. Click **Request an API key** and accept the terms of use.

:::note
The API key request requires you to describe how you intend to use the API. A brief description of your integration purpose is sufficient for approval.
:::

## Step 3: Copy the API Read Access Token

On the API settings page, locate the **API Read Access Token (v4 auth)** field and copy its value. This token is used as a Bearer token in all connector requests and is sufficient for all read operations and catalogue browsing.

:::note
If you also need to manage account favorites, watchlists, ratings, or custom lists, you must obtain a user-authorised `session_id`. This requires creating a request token, directing the user to approve it at TMDB, and then calling the `createSession` operation with the approved token.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations