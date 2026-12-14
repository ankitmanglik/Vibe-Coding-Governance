# UI/UX Prompts: Make Your App Look and Feel Professional

These two prompts help you improve how your app **looks and feels** once it already works. They are about the screens people see and click, not about the hidden logic behind them.

Use them **after** your app does what it should and you have saved a checkpoint (see [Checklist B](../checklists/B-every-session.md)). That way, if the AI breaks something while tidying up the design, you can go back.

| Prompt | Use it when | What you get back |
|---|---|---|
| [Prompt 1: UI/UX Audit](#prompt-1-uiux-audit) | You want an honest review of what's wrong with your screens before changing anything. | A prioritised list of problems, each with the exact fix. |
| [Prompt 2: UI Refinement](#prompt-2-ui-refinement) | You're happy with the overall design and want it to feel sharper and more polished. | Updated code, with a short reason for each change. |

**Tip:** Run the audit first, read the list, then ask the AI to apply only the fixes you agree with. Use the refinement prompt for a final polish.

---

### Prompt 1: UI/UX Audit

> **Context:** Paste this into your coding agent (Claude Code, Cursor, Lovable, Bolt, etc.) with the page or screen you want reviewed. Replace the text in square brackets with the type of app you are building.

```markdown
Act as a senior frontend UI/UX engineer. Review this web UI/code for [app type, e.g., SaaS dashboard/e-commerce/content tool].
Audit it across:
1. Visual hierarchy & layout rhythm (scannability, whitespace, alignment, information density)
2. Design system & styling consistency (color tokens/contrast, typography scale, light/dark mode, component variants)
3. Responsiveness & ergonomics (mobile vs. tablet vs. desktop breakpoints, overflow/clipping, clear primary actions, loading/empty/error states)
4. Accessibility & interaction (keyboard navigation/focus states, ARIA roles/labels, touch/click targets, reduced-motion support)

Return concrete, prioritized fixes with exact code/CSS changes—do not refactor unrelated business logic.
```

---

### Prompt 2: UI Refinement

> **Context:** Use this when the app already works and looks broadly right, and you want it to feel more polished. Check the result on a phone and a laptop before you accept it.

```markdown
Refine this web UI to feel sharper, cleaner, and more responsive while keeping existing behavior intact.
Focus on:
- Spacing, alignment, and visual grouping across viewports
- Subtle micro-interactions and state transitions (hover/focus/active states, skeleton/loading states, smooth layout/content transitions)
- Edge cases (long text/truncation/wrapping, narrow/wide screens, empty or error states)

Show the updated code and briefly explain why each change improves the user experience.
```

---

## Stay safe while polishing

- **Design changes should not change behaviour.** After the AI applies changes, click through your main tasks again (log in, save something, log out) to make sure they still work.
- **Watch for "while I was there" edits.** If the AI says it also changed logins, databases, or permissions, undo and ask it to stick to the visual changes only.
- **One batch at a time.** Apply a few fixes, check them, save a checkpoint, then do the next few.
