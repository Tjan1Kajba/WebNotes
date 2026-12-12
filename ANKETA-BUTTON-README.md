# Anketa Floating Button

## Overview
A floating "Anketa" button for the public board (javna ploča) that links to different surveys based on the scenario (A, B, or C).

## Scenarios
- **Scenario A**: https://1ka.arnes.si/a/cdf96940
- **Scenario B**: https://1ka.arnes.si/a/5386a974
- **Scenario C**: https://1ka.arnes.si/a/113549a4

## Features
1. **Floating button** - Appears at the bottom-right of the page
2. **Scenario detection** - Reads the `scenario` query parameter from the URL, defaults to A
3. **Modal interface** - Clicking the button opens a modal with scenario options
4. **Scenario badge** - The button displays the current scenario (e.g., "Scenario A")
5. **Direct links** - Each scenario button in the modal opens the respective survey

## Usage

### Basic Integration
Include the `anketa-button.html` file in your public board page:

```html
<!-- Include the anketa button -->
<script src="anketa-button.html"></script>
```

Or simply copy the HTML structure and JavaScript into your page.

### Setting the Scenario
The current scenario can be set via URL query parameter:

```
https://your-public-board.com/?scenario=A
https://your-public-board.com/?scenario=B
https://your-public-board.com/?scenario=C
```

If no scenario parameter is provided, it defaults to **Scenario A**.

### Customizing Scenario Detection
The JavaScript function `getCurrentScenario()` can be customized to detect the scenario based on:
- URL query parameters
- User session data
- Backend context
- Page context

Example customization:
```javascript
function getCurrentScenario() {
    // Your custom logic here
    // return detectedScenario;
    return 'A'; // default
}
```

## File Structure
- `anketa-button.html` - Main HTML file with embedded CSS and JavaScript
- `ANKETA-BUTTON-README.md` - This documentation

## Browser Support
- Chrome, Firefox, Safari, Edge (modern browsers)
- Mobile-friendly design with responsive modal

## Design Notes
- Button uses the 1ka green color (#25D366) for visual consistency
- Floating animation for subtle attention-drawing
- Accessible with proper contrast and focus states
- Modal can be closed with the × button or by clicking outside