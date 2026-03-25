---
name: Autofill Google Form
description: Automatically fill a Google Form by analyzing HTML, generating a filler script based on user data, and injecting it into the form's console, handling form-specific quirks.
---

# Skill Summary
When a user provides a Google Form link, your task is to automatically analyze the form fields and autofill the details based on the user's data.

# Step-by-Step Instructions

1. **Read User Profile / Data**: First, ensure you have the user's data. If it exists locally (e.g., in `user_profile.md`), review it to know what data to fill.
2. **Retrieve Form Content**: Use the `browser_subagent` tool to open the link and directly copy `document.documentElement.outerHTML` to get the entire page's HTML.
3. **Analyze the Form HTML**: Look for how questions are structured (usually `div[role="listitem"]` or `div[jscontroller]`). Note that Google Forms do not use standard `name` or `id` attributes on inputs.
4. **Generate Injection Code**: Create a precise JavaScript snippet based on these critical insights:
   - **Text Inputs**: Locate the nearest `<input type="text">` or `<textarea>` relative to the question text. You MUST explicitly change `.value` and then dispatch `input`, `change`, and `blur` events so Google Forms records the change internally into its state management.
   - **Checkboxes/Radios**: These are custom widgets like `div[role="checkbox"]` or `div[role="radio"]`. DO NOT try to set a `.checked` property on them. Instead, locate the specific option text, traverse up/down to its associated `div[role="radio"]/div[role="checkbox"]`, and simulate a click on it (e.g., `element.click()`).
5. **Autofill the Form**: Use the `browser_subagent` to execute your generated JavaScript snippet in the page's console. Do NOT submit the form unless explicitly requested. **Speed Optimization:** Do NOT instruct the subagent to take screenshots or visually verify the form afterwards. This takes too much time. Simply execute the script, complete the subagent task, and ask the user to manually verify the result in their browser.

# Example Script Structure
```javascript
// Example JS to inject
const fieldMapping = {
  "Name": "John Doe",
  "Gender": "Male"
};

document.querySelectorAll('div[role="listitem"], div[jscontroller]').forEach(item => {
    const questionText = item.innerText || "";
    
    // Example for Text Input
    if (questionText.includes("Name")) {
        let input = item.querySelector('input[type="text"], textarea');
        if (input && !input.readOnly) {
            input.value = fieldMapping["Name"];
            input.dispatchEvent(new Event('input', {bubbles: true}));
            input.dispatchEvent(new Event('change', {bubbles: true}));
            input.dispatchEvent(new Event('blur', {bubbles: true}));
        }
    }
    
    // Example for Radio/Checkbox
    if (questionText.includes("Gender")) {
        // Find the matching text label within this item block
        let labels = item.querySelectorAll('span, div');
        for (let label of labels) {
            if (label.innerText && label.innerText.trim() === fieldMapping["Gender"]) {
                // Click the nearest parent widget
                let container = label.closest('[role="radio"], [role="checkbox"], label'); // fallback to label
                if (container) {
                    container.click();
                    break;
                }
            }
        }
    }
});
```
