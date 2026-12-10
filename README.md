# Visor

Visor is a VS Code extension that turns the function under your cursor into an interactive flowchart. The chart updates as you move through the code or make edits. Click a node to jump to its source, or move your cursor in the editor to highlight the matching node.

## Quick start

1. Install Visor from the VS Code Marketplace.
2. Open a supported source file.
3. Click the Visor icon in the Activity Bar.
4. Place your cursor inside a function.

Visor supports Python, TypeScript, JavaScript, Java, C, C++, and Rust. It handles functions, classes, loops, conditionals, and exceptions. Flowcharts use different shapes for decisions, loops, and other statements, and follow your editor theme.

You can keep the flowchart in the sidebar, open it in a separate window, or export it as SVG or PNG.

## Cyclomatic complexity

Visor calculates cyclomatic complexity as you edit and marks complex nodes in the flowchart. Search for `Visor` in your editor settings to change the thresholds or customize how the indicators appear.

```json
{
  "visor.complexity.enabled": true,
  "visor.complexity.thresholds.low": 5,
  "visor.complexity.thresholds.medium": 10,
  "visor.complexity.thresholds.high": 20
}
```
