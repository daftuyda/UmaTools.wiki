# Optimizer Page

The Optimizer is the most feature-rich page on UmaTools. It helps you plan skill builds, calculate projected ratings, and optimize your skill point spending.

## Overview

This page combines three main functions:
1. **Skill Optimizer**: Find the best combination of skills within your budget
2. **Rating Calculator**: See your projected rating based on stats and skills
3. **Ideal Build Generator**: Auto-generate skill lists based on race aptitudes

## Budget & Mode Configuration

### Skill Points Budget

Set your total available skill points (default: 1200). The optimizer will find the best skill combination within this budget.

### Fast Learner Toggle

Enable this if your Uma has the Fast Learner ability. This applies a **-10% cost discount** on all skills, allowing you to fit more skills in your budget.

### Optimization Mode

Choose what you're optimizing for:

- **Rating**: Optimize for the final race evaluation score (default)
- **Trainer Aptitude Test**: Optimize for aptitude test exam scoring

## Race Configuration

Set your Uma's aptitudes to help the system understand which skills are relevant:

### Track Aptitudes
- **Turf**: Grass track competency (S to G grade)
- **Dirt**: Dirt track competency (S to G grade)

### Distance Aptitudes
- **Sprint**: Short distance races
- **Mile**: Mile-distance races
- **Medium**: Medium distance races
- **Long**: Long distance races

### Strategy Aptitudes
- **Front**: Front-runner strategy
- **Pace**: Stalker/pacer strategy
- **Late**: Late-push strategy
- **End**: End-game/closer strategy

## Ideal Skill Builder

Quickly generate a skill list based on your target race conditions:

1. Check the boxes for aptitudes you want to target
2. Click **"Generate Build"**
3. The system adds relevant skills to your skill list
4. Matching skill rows are highlighted

This is a great starting point before manually fine-tuning your build.

## Rating Calculator

Enter your Uma's final stats to see projected rating:

### Stats Input
- **Speed, Stamina, Power, Guts, Wisdom**: Enter values (0-1600 range)

### Character Settings
- **Star Rarity**: Select ★1 to ★5 (default ★3)
- **Unique Skill Level**: Select Lv1 to Lv6 (default Lv3)

### Calculated Results

The calculator displays:
- **Stats Score**: Points from your stat distribution
- **Skill Score**: Points from your selected skills
- **Unique Skill Bonus**: Additional points from your unique skill level
- **Projected Rating**: Total calculated rating
- **Rank Badge**: Visual display of your projected rank (G, G+, F, F+, etc.)
- **Progress Bar**: Shows progress to the next rank and points needed

## Skill Entry

### Adding Skills

1. Type a skill name in the input field
2. Auto-complete suggests matching skills
3. Enter the skill cost (or use the default if known)
4. The skill type is auto-detected (Golden, Yellow, Blue, Green, Red, Purple, IUS)

### Skill Types

| Type | Description |
|------|-------------|
| Golden | Rare powerful skills with high ratings |
| Yellow | Standard beneficial skills |
| Blue | Speed/acceleration focused skills |
| Green | Recovery and stamina skills |
| Red | Unique inherited skills |
| Purple | Special condition skills |
| IUS | Inherited Unique Skills |

### Live Optimization

As you add skills, the optimizer continuously calculates:
- **Best Score**: Maximum achievable score
- **Used Points**: Skill points spent
- **Remaining Points**: Budget left over
- **Aptitude Test Score**: (When in Aptitude Test mode)

### Selected Skills

Your selected skills appear in a list. Click a skill to remove it from your build.

## Build Management

### Copy Build

Click **"Copy Build"** to copy your current skill build to the clipboard. This creates a shareable string that includes all your selected skills.

### Load Build

Click **"Load Build"** to paste a previously saved build string. This restores all the skills from the copied build.

### Clear All

Click **"Clear All"** to remove all skills and start fresh.

## Tips

- Start with the Ideal Skill Builder to get a baseline, then fine-tune
- Watch the "Remaining Points" to avoid going over budget
- Some skills are mutually exclusive - the optimizer handles this automatically
- Use "Copy Build" to save builds you want to compare later
- The rank badge gives you a quick visual indicator of your build's strength

## Strategy

1. **Set your aptitudes first** - this ensures skill relevance
2. **Use Generate Build** for a starting point
3. **Check remaining budget** - if you have points left, add more skills
4. **Compare ratings** - use Copy/Load to compare different builds
5. **Consider Fast Learner** - if available, it significantly expands your options
