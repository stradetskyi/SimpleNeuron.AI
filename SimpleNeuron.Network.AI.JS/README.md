# Positive/Negative Image Recognition

A web app where you draw images and train a neural network to classify them as positive or negative.

## How It Works

1. Draw on the canvas (red pen)
2. Click "Save as Positive" or "Save as Negative" (collect at least 3 of each)
3. Click "Train Network"
4. Draw a new image and click "Recognize" to see the result

## Features

- **Interactive canvas** with mouse and touch support
- **Training** with built-in validation (requires both classes)
- **Visual preview** as a 25×25 pixel grid (blue)
- **Confidence scores** for each prediction
- **Sample management** — Clear erases drawing but keeps samples
- **Responsive design** — works on mobile and desktop

## Technical Details

- **Language**: HTML5 + CSS3 + JavaScript
- **Neural Network**: [brain.js](https://unpkg.com/brain.js) (via CDN)
- **Feature extraction**: 25×25 grid (625 binary features)
- **Network**: Hidden layer of 20 neurons, trained for 2000 iterations

## Customization

Edit values in the script section:

```javascript
const cellSize = 20;         // Grid cell size (smaller = more detail)
const brushSize = 20;        // Drawing brush width
{ hiddenLayers: [20] }       // Hidden layer neurons
```

## Browser Support

Chrome, Firefox, Safari, Edge, mobile browsers. Requires HTML5 Canvas support.

## Getting Started

Just open `index.html` in a web browser. No installation needed.

## Resources

- [brain.js Documentation](https://github.com/BrainJS/brain.js)
- [Canvas API Reference](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [Neural Networks Explained](https://www.3blue1brown.com/topics/neural-networks)
