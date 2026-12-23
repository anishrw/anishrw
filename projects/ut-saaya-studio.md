[← All projects](https://github.com/anishrw/anishrw#project-directory)

# UT Saaya Studio

[Browse the source and run the demo](https://github.com/anishrw/ut-saaya-studio)

## Audition and rehearsal video review

**August–November 2024 · React, Node.js, Mux and Firebase Authentication**

Our dance team needed a faster way to review audition and rehearsal videos. I built a shared space where members could upload clips, watch performances and give feedback.

## From review to choreography

I used Firebase Authentication to restrict access to team members and Mux for video playback. I designed a weighted scoring system that combined member evaluations to help the team plan 18 formations.

The team used the tool for more than 200 uploads across 36 members. Audition feedback took half as long.

## Rehearsal planning pilot

Moving a rehearsal to a different room meant updating the practice plan and nine hourly room coverage shifts. I built a local pilot that connects those records so a captain can move the remaining shifts in one edit. The team can continue using Slack for announcements.

## From a practice schedule to a dancer’s view

1. A captain defines the practice window, teaching blocks and coverage assignments.
2. A dancer checks their shift and records a late arrival or early departure without needing to share a reason.
3. A captain can copy a practice summary for Slack that excludes individual conflicts.

## Engineering decisions

I used Node.js and SQLite for the local pilot. The server checks roles and record ownership before granting access to a video or review. The formation editor interpolates positions between two formations and flags close approaches for a floor check.

## What I tested

A local load test combined 36 concurrent synthetic 2 MiB uploads and downloads, 36 draft saves and 96 dashboard reads with 200 existing submissions and 600 reviews. Browser tests covered video playback, linked room changes and private feedback. These are local tests, not production traffic.

The public build uses fictional demo identities and synthetic video. Team recordings, records and Slack channel IDs stay private.
