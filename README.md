# Autofill Google Form - Agent Skill

A robust, intelligent skill custom-built for **Antigravity**, but highly adaptable to any other AI agent (like ReAct agents, LangChain agents, AutoGPT). It securely and natively auto-fills Google Forms using dynamic JavaScript injection.

## Overview
Most "form filling" agent tools break on modern Google Forms because they rely on native `<input>` tracking. Google Forms relies heavily on hidden React-style internal state management and complex widget wrappers (`<div role="checkbox">` instead of checkboxes).

This skill provides the logical instructions necessary for an AI Agent to:
1. Parse the visual DOM of a Google Form.
2. Dynamically match question headers natively to a known user profile.
3. Generate and inject a precise `change/blur` event-dispatching payload into the browser console to satisfy Google's anti-bot state management.

## Installation / Usage

1. Copy `SKILL.md` to your agent's `/skills` or `/tools` library.
2. Provide your AI agent with access to a browser or active HTML DOM parsing tool.
3. Simply execute the prompt: `Autofill this Google Form based on my profile.`

### The Secret Sauce
The skill specifically instructs the agent to overcome Google's quirks by forcing the agent to attach `{bubbles: true}` event dispatches to the DOM immediately after changing an input value, guaranteeing successful form submission without visual confirmation loops.
