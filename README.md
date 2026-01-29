# Calabi-Yau Manifold Visualizer

An interactive 3D visualization of Calabi-Yau manifolds - the six-dimensional shapes that appear in string theory as the compactified extra dimensions of spacetime.

## Quick Start

Simply open `index.html` in a modern web browser. No build step or server required.

## Features

### Manifold Parameters
- **N (Complexity)**: Controls the number of "folds" in the manifold (2-12)
- **K (Twist Factor)**: Controls internal twisting of the surface (1-10)
- **Alpha (Phase)**: Rotates through different cross-sections of the manifold (0-2π)
- **Scale**: Adjusts the overall size of the visualization

### Visual Customization
- **Resolution**: Higher values create smoother surfaces (16-512)
- **Material Types**:
  - Standard Metallic - Realistic PBR material
  - Glass/Crystal - Transparent refractive material
  - Wireframe - Shows the underlying mesh structure
  - Normal Map - Color-coded surface orientation
  - Gradient - Smooth color transition based on position
- **Primary/Secondary Colors**: Custom color scheme
- **Metalness/Roughness**: Fine-tune material appearance

### Geometry Display
- **Show Faces**: Toggle surface visibility with adjustable opacity
- **Show Edges**: Display mesh edges with customizable color and opacity
- **Show Vertices**: Display mesh vertices as points with adjustable size, color, and opacity

### Animation
- **Auto Rotate**: Continuous rotation for viewing all angles
- **Rotation Speed**: Control how fast the manifold spins
- **Animate Phase**: Automatically cycles through alpha values

### Presets
- **Classic**: Standard n=5 Calabi-Yau visualization
- **Flower**: Petal-like structure with k=3
- **Star**: Eight-pointed star formation
- **Minimal**: Simple n=3 for clearer understanding
- **Complex**: High complexity n=10 surface
- **Helix**: Twisted helical structure

## Controls

- **Left-click + drag**: Rotate the view
- **Scroll wheel**: Zoom in/out
- **Right-click + drag**: Pan the camera

## Mathematical Background

Calabi-Yau manifolds are complex Kähler manifolds with a vanishing first Chern class. In string theory, they provide the geometry for the six extra spatial dimensions required by the theory.

This visualization uses a parametric representation that projects the higher-dimensional surface into 3D space, allowing us to observe the intricate folding patterns characteristic of these mathematical objects.

The parametric equations used here are based on:
```
x = r₁·cos(u)·cos(v) + r₂·cos(ku + α)·sin(v)
y = r₁·sin(u)·cos(v) + r₂·sin(ku + α)·sin(v)  
z = r₁·cos(v + α/2) + r₂·sin(v + α/2)
```
where r₁ and r₂ are radial functions depending on the n parameter.

## Technical Details

- Built with Three.js for WebGL rendering
- Uses OrbitControls for intuitive 3D navigation
- Supports high-DPI displays
- Responsive design works on desktop and mobile

## Browser Support

Works in all modern browsers with WebGL support:
- Chrome/Edge 79+
- Firefox 72+
- Safari 13+

## License

MIT
