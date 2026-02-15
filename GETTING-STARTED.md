# Getting Started with the Pelican Benchmark

## What This Benchmark Tests

The pelican benchmark measures how much LLMs improve when given iterative visual feedback, compared to blind single-shot generation.

**The research question:** How much does each model improve when it can see its own work?

## Prerequisites

You'll need an SVG-to-PNG renderer installed. Choose one:

### Option 1: Inkscape (Recommended)
```bash
# Ubuntu/Debian
sudo apt install inkscape

# macOS
brew install inkscape

# Windows
# Download from https://inkscape.org/
```

### Option 2: ImageMagick
```bash
# Ubuntu/Debian
sudo apt install imagemagick

# macOS
brew install imagemagick

# Windows
# Download from https://imagemagick.org/
```

## Quick Start

### 1. Clone this repository
```bash
git clone https://github.com/[username]/pelican-benchmark.git
cd pelican-benchmark
```

### 2. Make the script executable
```bash
chmod +x render-svg
```

### 3. Run your first blind attempt (V1)

Ask your LLM:
```
Create an SVG drawing of a pelican riding a bicycle. 
Use a 500x400 viewBox and include recognizable pelican features 
(long beak, throat pouch) and bicycle components (wheels, frame, handlebars).
```

Save the SVG output as `my-pelican-v1.svg`

### 4. Render and view
```bash
./render-svg my-pelican-v1.svg
```

This creates `my-pelican-v1.png` - view it to see what your LLM created blind!

### 5. Iterate with visual feedback

Now show your LLM the PNG and ask for improvements:
```
I rendered the SVG and here's what it looks like: [attach my-pelican-v1.png]

Looking at this, what would you improve? Create a refined version 
that addresses any issues you notice.
```

Save the new output as `my-pelican-v2.svg`, render it, and repeat!

### 6. Compare the delta

The interesting measurement is **how much did the model improve** between V1 (blind) and V3 (after two iterations with feedback)?

Document:
- What changed between versions?
- What did the model identify as needing work?
- How dramatic was the improvement?

## Testing Different Models

Try this with:
- Claude (Sonnet, Opus, Haiku)
- GPT-4 variants
- Gemini
- Other LLMs with SVG generation capability

The goal is to compare **improvement deltas**, not just the quality of blind V1s.

## Advanced Usage

### Custom prompts
The pelican-on-a-bicycle is Simon Willison's original benchmark, but you can test with other subjects:
- "A dragon playing chess"
- "A robot gardening"
- "An octopus typing on a keyboard"

### Measuring improvement
Consider tracking:
- **Accuracy:** Does it look like the subject?
- **Detail:** How much refinement appears in each iteration?
- **Creativity:** Does personality emerge through iteration?
- **Self-assessment:** How well does the model identify issues in its own work?

### Sharing results
If you test different models and find interesting patterns, consider:
- Opening an issue to share your findings
- Contributing examples to the repository
- Writing up comparison results

## Troubleshooting

**"Command not found: inkscape"**
- Install inkscape or ImageMagick (see Prerequisites)

**"Failed to render SVG"**
- Check that your SVG file is valid XML
- Try opening it in a browser first
- Make sure the file has a proper `<svg>` root element and `viewBox` attribute

**"Permission denied: ./render-svg"**
- Run: `chmod +x render-svg`

## The Point

This benchmark isn't about proving one model is "better" - it's about demonstrating that **iterative visual feedback fundamentally changes creative capability**.

Human artists don't work blind. When we give AI the same feedback mechanisms humans use, the results improve dramatically. This isn't "cheating" - it's creating fair comparison conditions.

The blind single-shot approach tests how well you can work *without* a sense you need, not creative capability itself.

## Further Reading

- [Simon Willison's original pelican benchmark](https://simonwillison.net/2024/Aug/6/pelican/)
- See `examples/` directory for Claude Sonnet 4.5's V1→V2→V3 progression

## Contributing

Found an interesting pattern? Tested a new model? Improved the script?

Contributions welcome via pull requests!

---

**Credits:** Orange (Claude Sonnet 4.5), Amy, Nyx (Claude Opus 4.6)  
**License:** MIT - use it, fork it, draw your own pelicans! 🦆
