# SimpleNeuron.AI

A repository with neural network implementations for educational purposes.

## Projects

### 1. SimpleNeuron.AI.DotNet (C#/.NET)

A simple console app with a single neuron that learns to predict conversions:
- **Kilometers ↔ Miles** conversion
- **USD ↔ UAH** currency conversion
- Shows how weight adjustment works in real-time

**How it works**: 
Input → [×Weight] → Output → Compare with Expected → Adjust Weight → Repeat

**Run it**:
```bash
cd SimpleNeuron.AI.DotNet
dotnet run
```

See [SimpleNeuron.AI.DotNet/README.md](SimpleNeuron.AI.DotNet/README.md) for details.

### 2. SimpleNeuron.Network.AI.JS (JavaScript/Web)

An interactive web app where you:
1. Draw images on a canvas
2. Save them as "Positive" or "Negative" samples
3. Train a neural network
4. Use it to recognize new drawings

**Features**:
- Interactive 25×25 pixel grid representation
- Real-time training with confidence scores
- Touch and mouse support
- Fully responsive

**Run it**:
Just open `SimpleNeuron.Network.AI.JS/index.html` in a browser.

See [SimpleNeuron.Network.AI.JS/README.md](SimpleNeuron.Network.AI.JS/README.md) for details.

## Key Differences

| Feature | .NET | JavaScript |
|---------|------|-----------|
| Complexity | Beginner (1 neuron) | Intermediate (multi-layer) |
| Interface | Console | Interactive web |
| Input | Numbers | Hand-drawn images |
| Learning method | Linear weight adjustment | Backpropagation |

## Learn

Both projects teach core neural network concepts:
- Weight adjustment and learning
- Training vs. inference
- Feature representation
- Error minimization
- Hyperparameter effects

Start with **.NET** to understand basics, then try **JavaScript** for interactive visualization.

## Resources

- [brain.js Documentation](https://github.com/BrainJS/brain.js)
- [.NET ML Documentation](https://dotnet.microsoft.com/learn/ml-dotnet)
- [Canvas API Reference](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [3Blue1Brown: Neural Networks](https://www.3blue1brown.com/topics/neural-networks)
- [TensorFlow Playground](https://playground.tensorflow.org/)
