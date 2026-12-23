[← All projects](https://github.com/anishrw/anishrw#project-directory)

# Synapse

**August 2026 · State Farm Hackathon**

A developer preparing a change needs to know which other services might be affected. I interviewed State Farm stakeholders to understand where that investigation slowed down, then built the Node.js search and dependency analyzer for our team’s coding assistant.

## How it worked

I used TF-IDF to rank relevant code across 22 repositories. The dependency analysis traced downstream connections, giving developers a way to investigate related code beyond the first search result. Our team mapped more than 120,000 relationships across 25,000 source files.

## Evaluation

I evaluated Synapse on 12 development stories. The analyzer returned results in under 800 milliseconds. Three engineering teams adopted the tool, and change impact analysis took 70% less time.

The project placed in the top 20 of 231 teams at the 2026 State Farm Hackathon. This overview omits internal code and data.
