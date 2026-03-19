# Narrat Engine Configuration Files Guide

Based on the narrat-engine GitHub repository and documentation, here are the configuration files used by narrat and their schemas:

## Main Configuration Files (in `public/data/`)

### 1. **config.yaml** - Main game configuration

yaml
gameTitle: string           # Game title
saveFileName: string        # Save file name
images:                     # Image paths mapping
  [key]: img/path/file.webp
dialogPanel:                # Dialog panel settings
  overlayMode: boolean
  rightOffset: number
  bottomOffset: number
  width: number
  height: number
textSpeed: number           # Text display speed
animateText: boolean
timeBetweenLines: number
layout:                     # Layout settings
  backgrounds:
    width: 1280
    height: 720
  dialogBottomPadding: number
  mobileDialogHeightPercentage: number
  verticalLayoutThreshold: number
  portraits:
    width: number
    height: number
screens: data/screens.yaml
buttons: data/buttons.yaml
skills: data/skills.yaml
scripts: data/scripts.yaml
audio: data/audio.yaml
characters: data/characters.yaml
items: data/items.yaml
quests: data/quests.yaml
hudStats:                   # HUD stats (currency, energy, etc.)
  [statName]:
    icon: img/path/file.webp
    name: string
    startingValue: number
    minValue: number
    maxValue: number (optional)
notifications:
  timeOnScreen: number
  alsoPrintInDialogue: boolean
saves:
  mode: manual | auto
  slots: number



### 2. **characters.yaml** - Character definitions

yaml
config:
  imagesPath: "./img/characters/"
characters:
  [characterId]:
    name: string
    style:
      color: color (name or hex)
      portraitCssClass: string (optional)
      boxCss: object (optional, CSS properties)
      textCss: object (optional, CSS properties)
    sprites:
      [pose]: filename.webp



### 3. **skills.yaml** - Skills system configuration

yaml
skills:
  [skillId]:
    name: string
    description: string
    startingLevel: number
    icon: img/path/file.webp
    hidden: boolean
skillOptions:
  xpPerLevel: number
  notifyLevelUp: boolean
skillChecks:
  rollRange: number
  skillMultiplier: number
  failureChance: number
difficultyText:            # Difficulty labels for skill check values
  - [threshold, label]



### 4. **items.yaml** - Inventory items

yaml
items:
  [itemId]:
    name: string
    description: string
    icon: img/path/file.webp
    onUse:
      action: jump | run
      label: string (script label to call)
      tag: string (optional, e.g., "always_interactable")



### 5. **quests.yaml** - Quest system

yaml
categories:
  - id: string
    title: string
quests:
  [questId]:
    title: string
    description: string
    objectives:
      [objectiveId]:
        description: string
        hidden: boolean (optional)



### 6. **screens.yaml** - Game screens/backgrounds

yaml
screens:
  [screenId]:
    background: img/path/file.webp
    buttons: (optional)
      - id: string
        enabled: boolean
        text: string
        position:
          left: number
          top: number
          width: number
          height: number
        anchor:
          x: number (0-1)
          y: number (0-1)
        action: string (button action)



### 7. **buttons.yaml** - Button definitions

yaml
buttons:
  [buttonId]:
    enabled: boolean
    text: string
    position:
      left: number
      top: number
      width: number
      height: number
    anchor:
      x: number
      y: number
    action: string



### 8. **audio.yaml** - Audio configuration

yaml
files:
  [audioId]:
    src: audio/file.ext
    loop: boolean (optional)
    volume: number (0-1, optional)
options:
  volume: number
  musicFadeInTime: number
  musicFadeInDelay: number
  musicFadeOutTime: number
audioTriggers:
  onPlayerAnswered: audioId
  onPressStart: audioId
  onSkillCheckFailure: audioId



### 9. **scripts.yaml** - Script file references

yaml
- data/script1.narrat
- data/script2.narrat



### 10. ***.narrat** - Game script files

Narrat scripts use a custom scripting syntax with:
- Labels (functions): `labelName:`
- Dialogue: `talk character pose "text"`
- Choices: `choice:` with options
- Conditions: `if (condition):`
- Skill checks: `roll checkId skill difficulty "text"`
- Variables: `set data.varName value`
- Jumps: `jump labelName`
- Commands: `play music audioId`, `wait ms`, `add_level skill amount`, etc.

## Sources
- https://github.com/liana-p/narrat-engine/tree/main/demo-template/public/data
- https://narrat.dev
