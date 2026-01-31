# Fireflies

A mesmerizing HTML5 Canvas animation that simulates glowing fireflies floating across a forest scene at night.

## Overview

Fireflies is a lightweight, pure JavaScript particle animation that creates realistic firefly behavior with blinking lights, organic movement patterns, and boundary collision detection. The animation is rendered on an HTML5 canvas overlaid on a serene forest background image.

## Features

- **Realistic Firefly Behavior**: Each firefly has its own velocity, blink rate, and movement pattern
- **Organic Movement**: Uses sine and cosine wave functions to create natural, floating motion
- **Blinking Effect**: Fireflies fade in and out at randomized intervals
- **Collision Detection**: Fireflies bounce off canvas boundaries to stay visible
- **Configurable Parameters**: Easy to adjust number of fireflies, speed, and animation settings
- **No Dependencies**: Pure vanilla JavaScript with no external libraries required

## Demo

Open `fireflies.html` in any modern web browser to see the animation in action.

## Tech Stack

- HTML5 Canvas API
- Vanilla JavaScript (ES5)
- CSS3

## Project Structure

```
fireflies/
├── css/
│   └── fireFlies.css           # Styling for canvas and wrapper
├── js/
│   └── fireFlies.js            # Main animation logic
├── fireflies.html              # Entry point HTML file
├── Silence_Forest_960x600.jpg  # Background image
└── README.md                   # This file
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/dootbin/fireflies.git
cd fireflies
```

### 2. Open in Browser

Simply open `fireflies.html` in your web browser:

```bash
# On macOS
open fireflies.html

# On Linux
xdg-open fireflies.html

# On Windows
start fireflies.html
```

Or serve with a local HTTP server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (with http-server installed)
npx http-server
```

Then navigate to `http://localhost:8000/fireflies.html`

## How It Works

### Firefly Particle System

Each firefly is created as an object with the following properties:

| Property | Description |
|----------|-------------|
| `x`, `y` | Current position on canvas |
| `xVelocity`, `yVelocity` | Movement speed and direction |
| `alpha` | Transparency level (0.2 - 0.9) |
| `color` | RGBA color (green-yellow glow) |
| `radius` | Size of the firefly (2-4 pixels) |
| `blinkRate` | Current blink cycle counter |
| `maxBlinkRate` | Maximum blink cycle length |

### Animation Loop

1. **Clear Canvas**: Removes previous frame
2. **Update Positions**: Apply velocity + sine/cosine wave modulation
3. **Blink Logic**: Toggle visibility based on blink rate cycle
4. **Collision Detection**: Reverse velocity when hitting boundaries
5. **Render**: Draw visible fireflies as glowing circles
6. **Repeat**: Request next animation frame (throttled to 15 FPS)

## Customization

Edit the following variables in `js/fireFlies.js` to customize the animation:

```javascript
numFlies = 20;      // Number of fireflies
range = 1.2;        // Wave motion amplitude
xSpeed = .7;        // Horizontal wave speed
ySpeed = .1;        // Vertical wave speed
fps = 15;           // Frames per second
```

### Changing Firefly Color

Modify the color property in the `fireFly` constructor:

```javascript
this.color = 'rgba(152, 255, 5, ' + this.alpha + ')';  // Green-yellow
// Change to:
this.color = 'rgba(255, 200, 50, ' + this.alpha + ')';  // Warm yellow
```

## Browser Compatibility

Works in all modern browsers that support HTML5 Canvas:

- Chrome
- Firefox
- Safari
- Edge
- Opera

## Contributing

Contributions are welcome! Feel free to submit a Pull Request with improvements or new features.

## License

This project is open source. Please check the repository for license information.
