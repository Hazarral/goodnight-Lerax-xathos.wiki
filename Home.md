# Goodnight, Lerax Xathos

Welcome to the development documentation of **Goodnight, Lerax Xathos**!

This wiki documents the game's gameplay systems, architecture, mechanics, and contribution guidelines.

Whether you're interested in creating new content, extending gameplay mechanics, or working on the underlying systems, use the guide below to find the relevant documentation.

---

## Contribution Guide

Not all contributions require programming knowledge. Most gameplay content is resource-based and can be created by following the existing contributor guidelines.

| I want to... | Contribution method | Start here |
|---|---|---|
| Create a new enemy | Resource-based | [Gameplay Contributor Guide](How-to-contribute-gameplay-content) |
| Create a new action / ability | Resource-based | [Gameplay Contributor Guide](How-to-contribute-gameplay-content) |
| Create new gameplay content | Resource-based | [Gameplay Contributor Guide](How-to-contribute-gameplay-content) |
| Introduce a new status effect | Code / Mod API | Status Effect Architecture (WIP) |
| Modify existing gameplay mechanics | Code contribution | Relevant system documentation (WIP) |
| Modify core architecture | Core development | Architecture Documentation (WIP) |

### Resource-Based Contributions

Most gameplay content is defined through Godot resources rather than custom code.

This means you can create new enemies, actions, and other supported gameplay content by following the existing resource definitions and contributor guidelines, without needing to understand the entire game architecture.

**Start here:** [How to Contribute Gameplay Content](How-to-contribute-gameplay-content)

### Code-Based Contributions

Some extensions require direct interaction with the game's implementation.

**Status effects** are treated as a Mod API extension point. Introducing a new status effect requires familiarity with the status lifecycle, its interactions with existing combat systems, and the global execution order.

Changes affecting global combat behavior should be discussed before implementation to ensure compatibility with existing mechanics.

**Note:** The game's DoT system has an established set of damage types. Introducing additional DoT types is not a supported contribution path.

---

## Gameplay Systems

| Documentation | Description |
|---|---|
| [Damage over Time (DoT)](DoT) | DoT instances, damage calculations, stacking, duration, and special effects |
| Status Effects (WIP) | Status effect lifecycle and interactions |
| Combat System (WIP) | Combat execution and turn ordering |
| AI System (WIP) | Enemy decision-making and behavior |

---

## Development & Architecture

For contributors interested in understanding or modifying the underlying implementation:

- Architecture overview
- Class and subsystem documentation
- Core combat mechanics
- Entity and resource management
- Development setup and conventions

---

## Contributing

Before submitting a contribution:

1. Identify the relevant contribution category.
2. Read its corresponding documentation.
3. Check existing implementations for examples.
4. Discuss architectural changes or new extension points before implementing them.
5. Submit your contribution through a GitHub Pull Request.

For questions, proposals, or discussions, feel free to open a GitHub Issue, or message me on discord using `hazarral` username.

**Thank you for your interest in contributing to Goodnight, Lerax Xathos!**