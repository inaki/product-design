# Module 07 — Visual design & design systems (basics)

**Goal:** Make the product clear, consistent, and accessible enough for real use and portfolio presentation — without turning into a pure visual design course.

## Learning outcomes

- Apply visual hierarchy, spacing, and typography intentionally  
- Build a small component set for your project  
- Hit basic accessibility standards (contrast, focus, targets, labels)  
- Know when to use a system vs. invent  

## Principles (practical)

1. **Hierarchy** — one primary action per view when possible  
2. **Consistency** — same thing looks and behaves the same  
3. **Spacing** — align to an 4/8pt rhythm; reduce visual noise  
4. **Type** — limit families; use size/weight for structure  
5. **Color** — semantic colors (danger, success); never color-only meaning  
6. **Content** — UI copy is design; write buttons as actions  

## Accessibility baseline (non-negotiable for ship)

- Text contrast roughly WCAG AA  
- Visible focus states  
- Touch targets ~44×44 px where relevant  
- Labels on inputs; do not rely on placeholder alone  
- Error messages that say how to fix  

Use Figma contrast plugins or browser tools; engineers can verify with axe later.

## Design systems for this curriculum

You are not building Material from scratch. You **are** building a **thin system** for your case study:

- Colors (brand + semantic + neutrals)  
- Type scale  
- Buttons, inputs, cards, modals as needed  
- Spacing tokens (even if only named styles)  

Reference existing systems (Material, Radix themes, shadcn patterns) rather than inventing unique controls without reason.

## Exercises

### A — UI audit of your mid-fi

List inconsistencies (3 button styles, random radii, mixed alignment). Fix systematically.

### B — Mini UI kit

One Figma page: components used in your prototype, documented with states (default/hover/disabled/error).

### C — High-fi pass

Polish core screens only. Keep edge states.

### D — Red team a11y

Checklist pass + fix. Note residual issues honestly in the case study.

## Ship criteria

- [ ] Visual hierarchy readable in grayscale screenshot  
- [ ] Mini component set for the project  
- [ ] A11y baseline addressed  
- [ ] High-fi screens for case study without inventing new flows  

## Pitfall

Spending two weeks on a logo while the flow still fails usability tasks. Visual polish comes after structure works.

## Next

→ [Module 08 — Portfolio & practice](../08-portfolio-career/)
