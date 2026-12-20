# What is it?

Stored in the repository root, the *AGENTS.md* file is just a *Markdown* file which its whole purpose is to guide *coding [[Agents|agents]]* in a codebase. It provides **context on the project and instructions for the development**.

It also behaves as the *entry point* of any *coding [[Agents|agent]]*, which then can redirect to other sub folders. The best practice is use is as a **router to other places and instructions**.
___
# Sample AGENTS.md file

``` markdown
# My Application Name 
Application use-case, description. Full context in @.ai/steering/ product.md 

## Stack
Summary in @.ai/steering/tech-stack.md — read before technical decisions.

## Development flow
This project uses Spec-Driven Development. 
1. Every feature has a spec in `.ai/sdd/specs/NNN-name/` 
2. Read the feature's `.status` BEFORE implementing anything
3. Never write code before `tasks:approved` 
4. Ambiguity during implementation: STOP and ask

## Rules that apply every session 
- NEVER expose one workspace's data to another 
- ALWAYS validate permissions on the server
```