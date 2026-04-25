# CLAUDE.md

Guidance for Claude Code when working in this Unity project.

## Project

- **Engine:** Unity 6000.4.3f1
- **Render pipeline:** URP (Universal Render Pipeline)
- **Target platforms:** Windows
- **Input system:** New Input System (com.unity.inputsystem 1.19.0)
- **Game concept:** <!-- one sentence: what this game is -->

> I'm new to Unity. Prefer clarity over cleverness. When introducing a new concept (ScriptableObject, coroutine, etc.), briefly explain what it is and why we're using it.

## Repo layout

Unity-generated folders — don't reorganize without asking:

- `Assets/` — all game content (scripts, scenes, prefabs, art, audio)
- `Packages/` — Unity package manifest (edit via Package Manager, not by hand)
- `ProjectSettings/` — project-wide settings (commit these)
- `Library/`, `Temp/`, `Logs/`, `obj/`, `Build/` — generated, **never edit or commit**

My code lives under `Assets/Scripts/`. Organize by feature (e.g., `Assets/Scripts/Player/`, `Assets/Scripts/Enemies/`), not by type.

## Coding conventions

- **Language:** C# with Unity's MonoBehaviour model
- **Naming:** `PascalCase` for classes, methods, public fields, and properties; `camelCase` for local variables and parameters; `_camelCase` for private fields
- **Serialization:** prefer `[SerializeField] private` over `public` for Inspector-exposed fields
- **File = class:** one MonoBehaviour per file, filename matches class name exactly (Unity requires this)
- **Namespaces:** use `GameName.Feature` (e.g., `MyGame.Player`)
- **Avoid:** `GameObject.Find`, `FindObjectOfType`, and string-based lookups in hot paths — cache references in `Awake`/`Start` or wire them via `[SerializeField]`
- **Per-frame cost:** nothing allocates in `Update` if avoidable; no `GetComponent` calls inside `Update` — cache in `Awake`

## Unity-specific things to remember

- **Don't edit scene/prefab files (`.unity`, `.prefab`) as text.** They're YAML but hand-editing corrupts them. Make scene changes by describing what I should do in the Editor, or by writing editor scripts.
- **Meta files matter:** every asset has a `.meta` file with a GUID. Don't delete or rename `.meta` files independently of their asset.
- **Generated folders:** never touch `Library/`, `Temp/`, `Logs/`, `obj/`, `Build/`.
- **Play mode:** I need to test changes by entering Play mode in the Editor — you can't run the game from the command line the way you'd run a normal program.

## Working style

- **Ask before adding packages** (Cinemachine, DOTween, etc.) — I want to understand what I'm pulling in.
- **Small steps.** Prefer making one script or one small feature work end-to-end over scaffolding many files at once.
- **Teach as you go.** If you use a Unity-specific pattern (coroutine, ScriptableObject, event, UnityEvent, C# event, singleton), add a one-line comment explaining why.
- **After writing a script**, tell me exactly what to do in the Unity Editor to wire it up (what GameObject to attach it to, what fields to drag in, what tags/layers to create).
- **Don't silently add `using` directives for packages that aren't installed.** If you need a package, say so.

## Gotchas I keep hitting

<!-- Add things here as you learn them. Examples:
- `[SerializeField]` fields need to be set in the Inspector or they'll be null
- Coroutines stop if the GameObject is disabled
- `Time.deltaTime` for frame-rate-independent movement
-->

## Useful references

- Unity Manual: https://docs.unity3d.com/Manual/
- Unity Scripting API: https://docs.unity3d.com/ScriptReference/
