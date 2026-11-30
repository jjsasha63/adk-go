# Unreleased Changes

## Breaking & Behavior Changes

- **workflow:** Agent-authored events in `workflow` with an empty `Content.Role` and no function call or response now keep `Content.Role` empty, so later model prompts omit them; author-less node outputs and function events still get the default role. Previously, the scheduler stamped `"model"` on those role-less events.
