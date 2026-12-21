[README.md](https://github.com/user-attachments/files/36630834/README.md)
# cs230-final-journal-# CS 230 Portfolio — The Gaming Room Software Design Document

This repository contains the completed software design document I produced for my client, The Gaming Room, in CS 230: Operating Platforms. The document works through the design of their game application and communicates that design to both the client and the development team.

## Summarize the client and their software requirements

The Gaming Room was my client. They had a game called Draw It or Lose It that existed only as an Android application, and they wanted it expanded into a web-based game that could run across multiple platforms — desktop browsers on Linux, Mac, and Windows, along with iOS and Android. The game is a team-based guessing game built around a library of stock drawings, and it had to support multiple concurrent game instances, each with its own teams and players. My job was to produce a software design document that evaluated the platform options and recommended an architecture the client and their developers could build from.

## What I did particularly well

The strongest part of the documentation was keeping it grounded in the client's actual constraints rather than drifting into abstract theory. When I evaluated the operating platforms, I tied every point back to what mattered for this specific game — cost at scale, licensing, and the ability to serve a large image library quickly. The recommendations stayed consistent with that reasoning instead of hedging, which makes the document something a team could actually act on.

## What the design process gave me for the code

Working through the design document first forced me to think about structure before syntax. Mapping out the domain model and the client-server relationship made the pieces clear before any code existed — the server as the single source of truth, the clients as thin consumers of a REST API. That up-front clarity meant the implementation had a plan to follow rather than being figured out on the fly, which is where most rework comes from.

## One part I would revise

If I could revise one piece, I would go back to the evaluation tables and add more concrete numbers — rough hosting costs, specific licensing figures, and performance expectations — rather than describing the tradeoffs qualitatively. A client making a real decision benefits from seeing the dollars and the limits side by side, and quantifying it would make the recommendation even harder to argue with.

## How I interpreted the user's needs, and why it matters

I interpreted the client's needs by separating what they said they wanted — one game on many platforms — from what that actually required underneath: a central server, a shared API, a scalable and affordable host, and a way to deliver images quickly. Every design choice traced back to one of those needs. Considering the user's needs this carefully matters because a design that ignores them produces software that technically works but doesn't fit — it costs too much, doesn't scale, or frustrates the people using it. The needs are the whole reason the software exists, so they have to drive the architecture rather than the other way around.

## How I approached the design, and what I would carry forward

My approach was to understand the problem fully before committing to a solution: read the requirements, identify the constraints, and only then weigh the platforms against them. Going forward I would keep that order and add a few techniques — building the domain model early to expose relationships, evaluating options against the client's specific constraints instead of generic pros and cons, and writing the recommendation as a clear decision with reasoning a non-technical client can follow. Starting from the user's requirements and working toward the architecture is a strategy that transfers to just about any design problem.
