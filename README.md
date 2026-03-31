# Skills

A collection of agent skills for native macOS / Apple platform development.

## Available Skills

### [appkit-autolayout](./skills/appkit-autolayout)

Comprehensive macOS AppKit Auto Layout guide covering NSView programmatic constraints, NSStackView, NSScrollView, NSSplitView, debugging techniques, and best practices.

**Topics covered:**
- Constraint creation (Layout Anchors, NSLayoutConstraint, VFL)
- NSView Auto Layout lifecycle (`updateConstraints`, `layout`, `needsLayout`)
- NSLayoutAnchor type-safe API
- NSLayoutGuide (replacing dummy spacer views)
- Intrinsic Content Size + Content Hugging / Compression Resistance
- NSStackView (gravity areas, `detachesHiddenViews`, visibility priority — macOS-specific behavior)
- NSScrollView document view layout
- NSWindow `contentLayoutGuide` for full-size content windows
- NSSplitView / NSSplitViewController `holdingPriority`
- macOS vs iOS Auto Layout differences
- Debugging: ambiguous layouts, unsatisfiable constraints, Debug View Hierarchy
- 12 common pitfalls with ❌/✅ code comparisons
- Complete practical Swift code examples

**Install:**
```bash
npx skills add citr/skills@appkit-autolayout
```

## Adding Skills

Each skill lives in `skills/<skill-name>/SKILL.md`. To add a new skill:

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with the skill content
3. Update this README

## License

MIT
