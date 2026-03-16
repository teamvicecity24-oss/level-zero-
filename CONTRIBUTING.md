# 🤝 Contributing to Level Zero Neighborhood Sprites

Thank you for your interest in contributing to our night neighborhood sprite collection! This guide will help you get started.

## 🎯 What We're Looking For

We welcome contributions that expand our night neighborhood theme:

### 🏘️ Neighborhood Elements
- **Buildings**: Houses, apartments, shops, offices
- **Infrastructure**: Streets, sidewalks, fences, utilities
- **Landscaping**: Trees, gardens, lawns, flowers

### 🌃 Night-Specific Items
- **Lighting**: Street lamps, window lights, decorative lights
- **Atmosphere**: Moon phases, clouds, shadows, silhouettes
- **Weather**: Rain, fog, storm effects

### 🐾 Animals & Wildlife
- **Domestic**: Cats, dogs in various poses and breeds
- **Wildlife**: Birds, squirrels, raccoons, nocturnal animals
- **Animations**: Walking, sitting, sleeping, eating states

### 🎮 Game Elements
- **Collectibles**: Fruits, gems, special items
- **Hazards**: Night-appropriate dangers
- **Decorations**: Park benches, trash cans, mailboxes
- **Interactive**: Usable neighborhood items

## 📋 Technical Requirements

### 📏 Sprite Specifications
- **Size**: Exactly 64x64 pixels
- **Format**: PNG with transparency
- **Style**: Pixel art with consistent aesthetic
- **Color**: Follow night theme palette
- **Orientation**: Top-down view

### 🎨 Color Palette Guidelines
- **Sky Colors**: #0a1551 to #000000 (night sky gradient)
- **Light Sources**: #ffffcc (moon), #ff9933 (street lamps), #ffcc66 (windows)
- **Building Colors**: #1a1a2e (dark blue), #2d2d2d (dark gray)
- **Ground Colors**: #1a1a1a (streets), #4d4d4d (sidewalks)
- **Accent Colors**: Use sparingly for highlights and details

### 🏷️ Naming Convention
```
category_subcategory_variant_color.png

Examples:
- buildings_houses_victorian_blue.png
- night_street_lamps_traditional.png
- animals_cats_sitting_orange.png
- decorations_benches_park_wood.png
- collectibles_bananas_bunch_yellow.png
```

## 🚀 How to Contribute

### 1. Fork the Repository
```bash
# On GitHub: Click "Fork" button
# Clone your fork:
git clone https://github.com/yourusername/level-zero-.git
cd level-zero-
```

### 2. Create a Branch
```bash
git checkout -b feature/your-contribution-name
```

### 3. Add Your Sprites
1. Create sprites following technical requirements
2. Place in appropriate `assets/` subfolder
3. Update corresponding `.tsx` tileset file
4. Test in Tiled Map Editor
5. Verify in game engine

### 4. Update Documentation
- Add new sprites to README.md count
- Update relevant documentation files
- Include usage examples if applicable

### 5. Submit Pull Request
```bash
git add .
git commit -m "Add [category] sprites: brief description"
git push origin feature/your-contribution-name
```
Then open a pull request on GitHub.

## 📁 Folder Structure

### 🏘️ Buildings (`assets/buildings/`)
```
buildings/
├── houses/           ← Single family homes
├── apartments/       ← Multi-unit buildings
├── shops/           ← Commercial buildings
└── offices/        ← Business buildings
```

### 🌃 Night Elements (`assets/night/`)
```
night/
├── moon/            ← Moon phases and effects
├── clouds/          ← Dark clouds and weather
├── street_lamps/    ← Various lighting fixtures
├── windows/         ← Lit building windows
└── shadows/         ← Building silhouettes
```

### 🐾 Animals (`assets/animals/`)
```
animals/
├── cats/            ← Domestic cats (various breeds)
├── dogs/            ← Domestic dogs (various breeds)
├── birds/           ← Birds (pigeons, sparrows, etc.)
├── squirrels/       ← Squirrel poses and animations
└── raccoons/        ← Raccoon activities
```

### 🎮 Game Elements (`assets/collectibles/`, `assets/decorations/`)
```
collectibles/
├── bananas/         ← Banana sprites and variants
├── ruby_stones/     ← Ruby gem sprites
└── mushrooms/       ← Red and white mushrooms

decorations/
├── benches/         ← Park and street benches
├── trash_cans/      ← Various trash containers
├── mailboxes/       ← Mailbox styles
├── flowers/         ← Garden and potted flowers
├── trees/           ← Tree types and sizes
└── playground/      ← Playground equipment
```

## ✅ Quality Standards

### 🎨 Art Quality
- **Consistency**: Match existing sprite style
- **Clarity**: Recognizable at 64x64 resolution
- **Detail**: Appropriate detail level for pixel art
- **Shading**: Proper lighting and shadows

### 🔧 Technical Quality
- **Transparency**: Clean alpha channels
- **Alignment**: Proper centering in 64x64 frame
- **Palette**: Consistent with night theme
- **Format**: Optimized PNG files

### 🎮 Game Integration
- **Collision**: Clear collision boundaries
- **Animation**: Smooth frame transitions
- **Scaling**: Look good at game resolution
- **Performance**: Optimized file sizes

## 📝 Pull Request Guidelines

### 📋 PR Checklist
- [ ] Sprites are 64x64 pixels
- [ ] Follow naming convention
- [ ] Use night theme color palette
- [ ] Include multiple variants when possible
- [ ] Update tileset files
- [ ] Test in Tiled and game
- [ ] Update documentation
- [ ] Add appropriate license information

### 📄 PR Template
```markdown
## Description
Brief description of your contribution.

## Changes Made
- Added X new sprites in [category]
- Updated [tileset files]
- Modified [documentation]

## Screenshots
[Include screenshots of sprites in Tiled]

## Testing
- [ ] Tested in Tiled Map Editor
- [ ] Tested in game engine
- [ ] No performance issues
```

## 🎯 Priority Areas

We're currently focusing on:

### 🏘️ High Priority
1. **Building Variety**: More house and shop styles
2. **Animal Animations**: Walking and sitting poses
3. **Night Lighting**: Street lamps and window effects
4. **Collectibles**: Game item variations

### 🌃 Medium Priority
1. **Weather Effects**: Rain, fog, lightning
2. **Vegetation**: Trees, flowers, gardens
3. **Infrastructure**: Fences, sidewalks, utilities
4. **Decorations**: Park equipment, street furniture

### 🐾 Low Priority
1. **Exotic Animals**: Less common wildlife
2. **Special Effects**: Particle systems, animations
3. **Seasonal Items**: Holiday decorations
4. **Easter Eggs**: Hidden details and surprises

## 🤝 Community Guidelines

### 💬 Communication
- Be respectful and constructive
- Provide helpful feedback
- Ask questions if unsure
- Share knowledge and tips

### 🎨 Art Feedback
- Focus on technical aspects
- Suggest improvements kindly
- Explain reasoning clearly
- Offer solutions, not just problems

### 🔄 Collaboration
- Work with existing contributors
- Build on previous work
- Credit inspiration sources
- Share techniques and tools

## 📞 Getting Help

- **Issues**: Report bugs or request features
- **Discussions**: Ask questions or share ideas
- **Wiki**: Find detailed guides and tutorials
- **Email**: Contact maintainers directly

## 🙏 Recognition

Contributors will be:
- Listed in README.md
- Credited in sprite metadata
- Mentioned in release notes
- Invited to contributor discussions

---

**Thank you for helping build amazing night neighborhoods! 🌃🏘️**

*Every contribution helps create better game worlds for everyone.*
