---
name: sprkly-save-idea
description: Turn a topic into a post idea with sprkly's hooks and outlines, then save it to Ideas.
---

# Save an idea

1. Ask what the post is about, if the user has not said.
2. Call `sprkly_list_idea_formats` for hooks, outlines, prompts and tips.
3. Write two or three ideas. Fill every gap with the user's own topic.
4. Never make up a fact, a number or a customer. A line like "I asked 10 people" is a claim too. Ask the user first.
5. Show the ideas. When the user picks one, call `sprkly_draft_post` with the words in `caption`.
6. Say it is saved under Ideas and that nothing is posted.
