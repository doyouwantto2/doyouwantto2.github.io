---
id: "etsubi"
name: "Etsubi"
description: "A forum on Japanese and Vietnamese cultures for students."
url: "https://etsubi.com"
stack:
  - "HTML"
  - "CSS"
  - "Javascript"
  - "Rust"
  - "SQL"
pubDate: 2026-10-10
---

## Introduction

Etsubi (越日) is a cultural exchange forum for Vietnamese and Japanese people, mainly aimed at students who want to learn about each other's culture and language. The name is something our team stitched together: **Etsu** (越 - Viet) and **bi** (from 日 - Nichi, Japan).

It started as the final project for our Internet and Web Technology course. The course was all about frontend, but we decided to go further and build the whole system. There were five of us: two on design and UI, one on frontend features, one on user requirements, and me on the backend.

## What it does

On the surface Etsubi looks like a normal forum: you can write posts, comment, reply, react, bookmark, tag posts, follow people and get notifications. What makes it a bit different are two things:

- **Automatic translation.** Every post and comment can be translated into the reader's native language (Vietnamese, Japanese or English), so a Vietnamese student and a Japanese student can talk without a shared language.
- **Places on a map.** Posts and comments can pin a cultural place on an interactive map (MapLibre with OpenStreetMap data), so a post about a temple or a street food stall can show exactly where it is.

There is also a full moderation system with three roles (`user`, `moderator`, `admin`) and account states like `pending`, `active`, muted and `banned`.

Here is the whole system at a glance:

![](assets/etsubi-overview.png)

## Picking the architecture

The hardest part wasn't writing endpoints, it was deciding how the code should be organized.

At first I went with Clean Architecture, but it quickly felt over-engineered for a course project. Too many layers, too many interfaces for something that had to be done in a few months. So I stepped back and read about other architectures before deciding what to do. Of course architecture and code organization aren't the same thing, and what I paid the most attention to was how each tool actually works, because the tools end up shaping the code more than any diagram does.

The backend is an HTTP server built with **Actix-web**, **Diesel** and **PostgreSQL**. With Diesel as the ORM, it generates a `schema.rs` file from the migrations so the tables can be used directly from Rust with compile-time checks. That changes the code organization a bit, since the schema lives in one place and every repository depends on it. The data itself revolves around 11 entities, with `users` and `posts` in the middle:

![](assets/etsubi-entities.png)

In the end I kept three main layers, borrowed loosely from DDD:

- **presentation**: handlers, DTOs and the OpenAPI docs.
- **domains**: the business rules, split by feature (auth, post, comment, translation, notification...). Each domain has its own service, error type and a repository trait.
- **infrastructure**: the Diesel repositories that implement those traits, plus everything that talks to the outside world (Gemini/DeepSeek for translation, Google OAuth, Resend for email).

![](assets/etsubi-architecture.png)

## One rule to keep it simple

To keep the flow easy to follow, I set one rule: **services never call each other.** A service can only talk to repositories (its own or another domain's), and if a feature needs several services, the handler is the one that puts it together. This is the dependency map from the project docs: every arrow goes down from a service to a repository, never sideways.

![](assets/etsubi-calling-rule.png)

The trade-off is that a lot of logic ends up in the handlers, and some complicated cases get a bit awkward to write. But in return, every domain stays independent, there are no circular dependencies, and when something breaks you only need to look at one handler to see the whole story. For a team where most people were not backend developers, that was worth it.

## Things I learned along the way

**Revoking JWTs without a blacklist.** JWT is stateless, which is nice until you want to log a user out of every device or ban them right away. Instead of keeping a list of revoked tokens, each user has a `token_version` in the database. Every token carries that version, and the middleware compares them on each request. Logging out or banning someone just bumps the number, and all old tokens die instantly.

**Translation is expensive, so cache it.** Calling an LLM for every page view would be slow and cost a lot. The language of each post is detected with `whichlang`, and if it's already in the reader's language nothing happens. Otherwise the backend first looks in the `post_translation` / `comment_translation` tables, and only calls Gemini or DeepSeek when there is no saved translation. When the original is edited, the cached translations are soft-deleted. The translation client is also optional, so if no API key is set the server still runs and the endpoint just returns `503`.

![](assets/etsubi-translation-flow.png)

**Rust makes permissions feel safer.** RBAC has a lot of small rules: a moderator can mute a user but not another moderator, an admin can't delete their own account, nobody can edit a hidden post... With Rust's type system and `thiserror`, every domain error maps to a clear HTTP status, and I could write integration tests for each role pair (user vs moderator, moderator vs admin, and so on). There are more than 150 integration tests running against a real PostgreSQL in CI.

**Simple rate limiting is enough.** To stop spam, posts and comments are rate limited per user (by default one post every 30 seconds and at most 10 per hour). It's just a counter in memory, which resets on restart, but for one backend instance that is all we needed.

## Result

The whole stack runs with Docker Compose (PostgreSQL, the Rust backend and the static frontend), and the API is documented with Swagger through `utoipa`. The frontend stays in plain HTML, CSS and JavaScript on purpose, so the logic would still work if the team ever moves to a framework.

For me, the biggest takeaway was learning that a "good" architecture depends on the team and the deadline. Clean Architecture isn't wrong, but a smaller set of rules that everyone can follow beat a perfect design that nobody has time to finish.

[Github](https://github.com/CNVN2024-2-Boiz/etsubi)
