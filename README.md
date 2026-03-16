# 🌃 Level Zero - Night Neighborhood Sprites for Tiled

A comprehensive collection of 64x64 pixel sprites for creating night-themed neighborhood levels in Tiled Map Editor.

## 🎯 Purpose

This repository contains all the sprites needed to build atmospheric night-time neighborhood levels for your game, including:

- 🏘️ **Neighborhood Buildings**: Houses, apartments, shops
- 🌃 **Night Elements**: Moon, clouds, street lamps, lit windows  
- 🐾 **Animals**: Cats, dogs, birds, squirrels, raccoons
- 🎮 **Game Elements**: Collectibles, hazards, decorations
- 🛤️ **Infrastructure**: Streets, sidewalks, fences, lawns

## 📁 Directory Structure

```
assets/
├── neighborhood/           ← 64x64 neighborhood tiles
│   ├── buildings/        ← Houses, apartments, shops
│   ├── streets/          ← Roads, sidewalks, crosswalks
│   ├── lawns/            ← Grass, yards, gardens
│   └── fences/           ← Various fence types
├── night/               ← Night-specific elements
│   ├── moon/             ← Moon phases
│   ├── clouds/           ← Dark storm clouds
│   ├── street_lamps/     ← Street lighting fixtures
│   ├── windows/          ← Lit building windows
│   └── shadows/          ← Building silhouettes
├── animals/             ← Neighborhood wildlife
│   ├── cats/             ← Cat sprites and animations
│   ├── dogs/             ← Dog breed sprites
│   ├── birds/            ← Birds on wires and rooftops
│   ├── squirrels/        ← Squirrel poses
│   └── raccoons/        ← Raccoon night activities
├── decorations/         ← Neighborhood details
│   ├── benches/          ← Park and bus stop benches
│   ├── trash_cans/       ← Residential and public bins
│   ├── mailboxes/        ← Various mailbox styles
│   ├── flowers/          ← Garden and potted flowers
│   ├── trees/            ← Different tree types
│   └── playground/       ← Swing sets, slides, equipment
└── collectibles/        ← Game collectibles
    ├── bananas/          ← Banana sprites
    ├── ruby_stones/      ← Ruby gem sprites
    └── mushrooms/        ← Red and white mushrooms

tilesets/               ← Tiled tileset configuration files
├── neighborhood.tsx    ← Main neighborhood tiles
├── night_elements.tsx   ← Night theme tiles
├── animals.tsx         ← Animal sprites
├── decorations.tsx     ← Decoration tiles
└── collectibles.tsx   ← Game collectibles

levels/                 ← Example Tiled levels
├── night_neighborhood.json  ← Main level template
└── examples/               ← Additional level examples

docs/                   ← Documentation and guides
├── sprite_guide.md     ← Sprite creation guidelines
├── tiled_setup.md      ← Tiled configuration
└── color_palette.md    ← Color scheme reference
```

## 🎨 Art Style & Specifications

### 📏 Technical Requirements
- **Size**: All sprites are 64x64 pixels
- **Format**: PNG with transparency support
- **Style**: Pixel art with consistent color palette
- **Orientation**: Top-down view for Tiled compatibility

### 🌙 Night Theme Color Palette
- **Sky Gradient**: #0a1551 → #000000 (deep blue to black)
- **Moon**: #ffffcc (pale yellow) with white glow
- **Street Lamps**: #ff9933 (warm orange glow)
- **Windows**: #ffcc66 (yellow interior light)
- **Buildings**: #1a1a2e (dark blue), #2d2d2d (dark gray)
- **Streets**: #1a1a1a (dark asphalt gray)
- **Sidewalks**: #4d4d4d (medium concrete gray)

## 🚀 Quick Start

### 1. Clone Repository
```bash
git clone https://github.com/teamvicecity24-oss/level-zero-.git
cd level-zero-
```

### 2. Import to Tiled
1. Open Tiled Map Editor
2. Create new map (64x64 tiles, recommended 40x25 size)
3. Import tilesets from `tilesets/` folder
4. Start building your night neighborhood!

### 3. Use with Your Game
Your game engine already supports loading these levels:
- Press 'L' in-game to open level selector
- Select your night neighborhood level
- Press Enter to play!

## 🎮 Game Integration

This sprite collection is designed to work seamlessly with your existing game engine:

- **Collectibles**: Bananas, ruby stones, red/white mushrooms
- **Hazards**: Ghosts (perfect for night theme!), spikes, bears, fire
- **Characters**: All existing player sprites supported
- **Physics**: Collision detection built into your game engine

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

### 📋 Contribution Requirements
- All sprites must be 64x64 pixels
- Use consistent pixel art style
- Follow night theme color palette
- Include multiple color variants when possible
- Use descriptive naming convention

### 🏷️ Naming Convention
```
category_subcategory_variant_color.png
Examples:
- buildings_houses_victorian_blue.png
- night_street_lamps_traditional.png
- animals_cats_sitting_orange.png
- collectibles_bananas_bunch.png
```

### 📝 Adding New Sprites
1. Create sprite following technical specs
2. Place in appropriate `assets/` subfolder
3. Update corresponding `.tsx` tileset file
4. Test in Tiled and game
5. Submit pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **Tiled Map Editor**: https://www.mapeditor.org/
- **Main Game Project**: [Your Game Repository]
- **Issue Tracker**: https://github.com/teamvicecity24-oss/level-zero-/issues

## 🎯 Roadmap

- [ ] Complete building sprite collection (20+ variants)
- [ ] Add animal animations (walking, sitting, sleeping)
- [ ] Create decoration variety (benches, trash cans, etc.)
- [ ] Implement night lighting effects
- [ ] Add example levels and tutorials
- [ ] Create sprite creation tools and templates

## 🌟 Features

### 🏘️ Neighborhood Variety
- **Residential**: Single family homes, apartments, condos
- **Commercial**: Shops, restaurants, offices
- **Infrastructure**: Streets, sidewalks, utilities
- **Landscaping**: Lawns, gardens, trees, fences

### 🌃 Night Atmosphere
- **Lighting**: Street lamps, window lights, moon glow
- **Weather**: Dark clouds, moon phases, stars
- **Shadows**: Building silhouettes, ambient shadows
- **Details**: Lit windows, porch lights

### 🐾 Living Neighborhood
- **Domestic Animals**: Cats, dogs in various poses
- **Wildlife**: Birds, squirrels, raccoons
- **Animations**: Walking, sitting, sleeping states
- **Behaviors**: Day/night appropriate activities

### 🎮 Game-Ready Elements
- **Collectibles**: Your custom game items
- **Hazards**: Night-appropriate dangers
- **Interactive**: Usable decorations
- **Physics**: Collision-ready sprites

---

**Build amazing night neighborhoods! 🌃🏘️**

*Part of the Level Zero sprite collection series*
