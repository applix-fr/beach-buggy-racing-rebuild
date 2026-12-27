# AGENTS.md — Beach Buggy Racing Rebuild (Godot 4)

## Project
- Godot 4 project in `godot/`.
- Target: Web (HTML5/WASM, WebGL 2, Compatibility renderer) + desktop (Windows/Linux/macOS).
- Scripting: GDScript first; GDExtension only if proven performance need (WASM GDExtension experimental).

## Kaneo (task tracking)
- Workspace: Aplix (`GAiYlKA3Nr2yEh3Ea40IY0f0tvK4rjQ0`).
- Project: Beach Buggy Racing Rebuild (`vk3zboxl5zlulj38a4qs2913`, slug `beach-buggy-racing-rebuild`).
- No tasks created yet.
- MCP tools: `mcp__kaneo` (create_task, list_tasks, update_task_status, ...).

## Godot 4 Web export notes (verified via Context7)
- Web exports use WebGL 2.0 only, Compatibility renderer (`gl_compatibility`); Forward+/Mobile not supported.
- `rendering/renderer/rendering_method.web` defaults to `gl_compatibility`.
- Default export templates omit GDExtension support; build with `dlink_enabled=yes` if needed.

## Git workflow
- Remote: https://github.com/applix-fr/beach-buggy-racing-rebuild (org applix-fr).
- On every completed task: commit and push to `main`.