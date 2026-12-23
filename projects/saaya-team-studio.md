[← All projects](https://github.com/anishrw/anishrw#project-directory)

# Saaya Team Studio

Moving a rehearsal to a different room meant updating the practice plan and nine hourly room coverage shifts. I built a local pilot that connects those records so a captain can move the remaining shifts in one edit. The team can continue using Slack for announcements.

## From a practice schedule to a dancer’s view

1. A captain defines the practice window, teaching blocks and coverage assignments.
2. A dancer checks their shift and records a late arrival or early departure without needing to share a reason.
3. A captain can copy a practice summary for Slack that excludes individual conflicts.

## Engineering decisions

I used Node.js and SQLite for the local pilot. The server checks roles and record ownership before granting access to a video or review. The formation editor interpolates positions between two formations and flags close approaches for a floor check.

## What I tested

A local load test combined 36 concurrent synthetic 2 MiB uploads and downloads, 36 draft saves and 96 dashboard reads with 200 existing submissions and 600 reviews. Browser tests covered video playback, linked room changes and private feedback. These are local tests, not production traffic.

The source repository is private. This page contains no team recordings or participant records.
