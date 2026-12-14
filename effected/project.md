---
type: Project
title: effected shared knowledge
description: Knowledge that spans effected's repositories, kept as one OKF bundle that each repository can mount.
status: draft
---

# effected shared knowledge

## Purpose

This bundle holds what is true across effected's repositories rather than inside one of them: decisions and
conventions that the effected monorepo, the website and the skills marketplace all follow. A repository mounts
it read-only through its okfit config.

## Boundaries

It owns cross-repository knowledge. Each repository keeps its own bundle for what is local to it, and moves a
concept here only when a second repository depends on it.

## Non-goals

No code, and no copy of a concept that belongs to one repository.
