# Repository purpose

This repository is a central marketplace for reusable AI assistant instructions, standalone agents and skills, and installable plugins. It is intended to provide generic development support across application stacks; for example, enabling an application plugin can make the relevant agents and skills available when building an Angular frontend with a .NET API backend.

Keep standalone content in `skills/`, `agents/`, and `instructions/`; bundle related content under `plugins/`. Register every plugin in both marketplace manifests so Copilot-compatible clients can discover and install it.
