# Axe YAML Recorder

A Chrome extension that records user interactions on any webpage and exports them as a YAML script for use with **Axe Monitor**. This extension has been developed and tested specifically for Axe Monitor workflows and has not yet been tested for other Axe DevTools CLI use cases.

---

## What It Does

The Axe YAML Recorder watches your browser activity while recording and captures:

- **Clicks** on buttons, links, inputs, and other interactive elements
- **Typed text** in text fields, email inputs, textareas, and custom components
- **Key presses** for Enter, Tab, and Escape
- **Dropdown selections** from `<select>` elements
- **Interactions inside iframes** and Shadow DOM components

When you're done, it exports a `.yaml` file ready to use with **Axe Monitor**. Use with other Axe DevTools CLI workflows has not yet been tested.

---

## How It Works

The extension runs a content script (`content.js`) on every page you visit. When recording is active, it listens for DOM events (`click`, `focusin`, `focusout`, `input`, `keydown`, `change`) and converts each interaction into a YAML action string.

It uses an advanced selector engine that prioritizes selectors in this order:
1. QA attributes (`data-test`, `data-cy`, `data-qa`, etc.)
2. Accessibility attributes (`aria-label`, `title`, `alt`)
3. Standard `id` and `name` attributes
4. Visible text content
5. Structural CSS path fallback

All recorded actions are stored in `chrome.storage.local` and shown in a live preview panel.

---

## Getting Started

### 1. Install the Extension

1. Clone or download this repository.
2. Open Chrome and go to `chrome://extensions`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the project folder.

### 2. Open the Side Panel

Click the **Axe YAML Recorder** icon in your Chrome toolbar. The recorder opens as a side panel.

### 3. Record Your Actions

1. Enter a **Project Name** (used as the script name and filename on export).
2. Navigate to the page you want to test.
3. Click **Start Recording** — a red pulsing indicator confirms recording is active.
4. Interact with the page normally (click, type, select, etc.).
5. Each action appears instantly in the **Live Preview** list.

### 4. Add Manual Steps (Optional)

While recording, you can insert additional steps from the panel:

- **Analyze Step** — adds an accessibility analysis checkpoint. Optionally enter a title (e.g., `Home Page`) before clicking **Add Analyze Step**.
- **Wait Step** — adds a timed pause. Enter a number of seconds and click **Add Wait Step**.

### 5. Review and Edit

- Each recorded action is listed in the live preview.
- Click the **✕** button next to any action to delete it.

### 6. Export

1. Click **Stop Recording**.
2. Click **Export YAML**.
3. A `.yaml` file will download automatically, named after your project.

---

## Exported YAML Format

```yaml
---
projects:
- name: My Project
  id: My Project
  pageList:
  - name: My Project
    url: https://example.com
    actions:
    - click element "//button[@id='submit']"
    - type "hello@example.com" into element "//input[@id='email']"
    - press "ENTER" on "//input[@id='email']"
    - analyze with title "Home Page"
    - wait for 3s
```

---

## Options

| Option | Description |
|---|---|
| **Visual Highlighter** | Toggles a red dashed border around elements as you hover during recording. |
| **Project Name** | Sets the name used in the exported YAML and the downloaded filename. |

---

## Notes

- Refreshing the page during recording will not lose previously captured actions — they persist in `chrome.storage.local`.
- If the extension is updated while a page is open, refresh the page to re-attach the content script.
- The extension works across iframes and Shadow DOM elements automatically.
