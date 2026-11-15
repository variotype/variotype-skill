---
name: variotype
description: Design websites and apps in Variotype through its MCP server. Use when the user asks to design, mock up or prototype a page or app in Variotype, or to build a Variotype design into this codebase.
---

# Variotype

Requires the `variotype` MCP server (https://variotype.com/mcp). If its tools aren't available, read https://variotype.com/install.md and follow it.

## Design with your own plan (0 AI Credits)
1. Call `list_projects`. Use the project the user named, or ask which one.
2. Call `get_design_guide` and follow it: the project's design.md (colors, type, components) wins over your defaults.
3. Write one complete, responsive HTML/CSS/JS page. No external build step. Real copy, no lorem ipsum.
4. Call `save_design`. Share the link it returns.
5. For changes, edit the same code and call `save_design` with the same design id. It saves a new version.

## Design with Variotype (spends AI Credits)
Use `generate_design` only when the user asks Variotype to design it, or names a model. Say it spends AI Credits before you call it.

## Build a design into this codebase
1. Call `get_design` for the code and a screenshot.
2. Rebuild it with this project's framework and components. Match layout, spacing and type.
3. Tell the user what you couldn't match.
