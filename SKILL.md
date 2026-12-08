---
name: variotype
description: Design websites and apps in Variotype through its MCP server. Use when the user asks to design, mock up or prototype a page or app in Variotype, or to build a Variotype design into this codebase.
---

# Variotype

Requires the `variotype` MCP server (https://variotype.com/mcp). If its tools aren't available, read https://variotype.com/install.md and follow it.

## Design with your own plan (free)
1. Call `list_projects`. Use the project the user named, or ask which one.
2. Call `get_design_guide` and follow it: the project's design.md (colors, type, components) wins over your defaults.
3. Write one complete, responsive HTML/CSS/JS page. No external build step. Real copy, no lorem ipsum.
4. Call `save_design`. Share the link it returns.
5. For changes, edit the same code and call `save_design` with the same design id and every file of the design. It saves a new version.

## Design with Variotype (paid from your balance)
Use `generate_design` only when the user asks Variotype to design it, or names a model. Say it is paid from their balance before you call it.
1. Call `list_models` and pick the model the user named. Each model has its estimated cost in US dollars.
2. Call `generate_design` with that model and `workspace_id` for a new project, or `project_id` to add a design to an existing project.
3. Call `get_status` with the design id until `done` is true.

## Build a design into this codebase
1. Call `get_design` with `include_files: true` for the code and a screenshot.
2. Rebuild it with this project's framework and components. Match layout, spacing and type.
3. Tell the user what you couldn't match.
