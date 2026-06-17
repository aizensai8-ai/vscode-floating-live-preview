# VS Code Floating Live Preview

A simple trick to keep a **live, clickable code preview floating over a maximized VS Code** — perfect for coding on a single monitor without constantly alt-tabbing.

Built with free tools: **VS Code + Live Server + Brave (any Chromium browser) + Microsoft PowerToys**.

## The problem

Coding on one monitor means constantly shrinking VS Code to see your Live Server preview. Shrinking the window makes your HTML/JS panes tiny and hard to work with.

## The solution

Use PowerToys' **Crop and Lock (Reparent mode)** to pull your live preview into a floating, clickable window — then fix the browser so it keeps updating even when fully covered by VS Code.

## Steps

1. Install **PowerToys** (free, from the Microsoft Store).
2. Run your page with **Live Server** in your browser.
3. Press **`Win + Ctrl + Shift + R`** (Crop and Lock → Reparent) and drag a box around just the page content. It pops into a floating, clickable window.
4. **The catch:** when VS Code fully covers the browser, the browser stops rendering (a power-saving feature), so the preview freezes.
5. **The fix:** add these flags to your browser shortcut's **Target** field (right-click shortcut → Properties → Target → add a space after the last quote, then paste): --disable-backgrounding-occluded-windows --disable-renderer-backgrounding --disable-background-timer-throttling
6. Fully close and reopen the browser from that shortcut. Now the preview updates live even when covered.

## Works with any Chromium browser

I used Brave, but the same flags work for **Chrome** and **Edge** too — just edit that browser's shortcut.

## Full write-up

I wrote a detailed tutorial with screenshots here: [Read the full tutorial on Dev.to](https://dev.to/sai_kiran_057ba06a7b4fd6d/how-i-made-a-live-code-preview-float-over-vs-code-48jl)

## Tradeoff

Disabling throttling means covered/minimized browser tabs use more CPU/battery — fine on desktop or while plugged in.
