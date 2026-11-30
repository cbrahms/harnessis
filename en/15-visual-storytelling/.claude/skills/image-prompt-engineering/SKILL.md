---
name: image-prompt-engineering
description: "A prompt-writing guide for AI image generation (Gemini/DALL-E/Midjourney). An image-prompter extension skill providing per-composition prompt templates, a style keyword dictionary, consistency techniques, and negative prompt patterns. Use when optimizing AI image generation prompts — 'image prompts,' 'AI image styles,' 'prompt writing,' 'composition keywords,' 'style consistency,' 'negative prompts,' and similar requests. Note: generating the images themselves or retouching is outside this skill's scope."
---

# Image Prompt Engineering — AI Image Prompt Writing Guide

The prompt structures, style keywords, and consistency-technique reference the image-prompter agent applies during AI image generation.

## Target Agents

`image-prompter` — applies this skill's prompt patterns and keywords directly to image generation.

## Prompt Structure Formula

### 5-Layer Prompt Structure
```
[1. medium/style] + [2. composition/camera] + [3. subject description] + [4. environment/background] + [5. lighting/mood]
```

#### Layer 1: Medium/Style
| Category | Keywords | Effect |
|----------|----------|--------|
| Photography | "editorial photography", "professional photo" | Realistic |
| Illustration | "digital illustration", "vector art" | Graphic |
| Watercolor | "watercolor painting", "soft watercolor" | Lyrical |
| Oil painting | "oil painting", "impressionist oil" | Classic |
| Minimal | "minimalist flat design", "simple clean" | Modern |
| Cinematic | "cinematic still", "movie scene" | Dramatic |
| Animation | "anime style", "Studio Ghibli inspired" | Anime |
| 3D render | "3D render", "isometric 3D" | Dimensional |

#### Layer 2: Composition/Camera
| Composition | Keywords | Use |
|-------------|----------|-----|
| Wide shot | "wide shot", "establishing shot" | Introducing places, scale |
| Medium shot | "medium shot", "waist-up" | Introducing people, dialogue |
| Close-up | "close-up", "macro detail" | Emotion, detail |
| Bird's eye | "bird's eye view", "top-down" | Overall structure, isolation |
| Low angle | "low angle shot", "worm's eye" | Grandeur, dominance |
| Over-the-shoulder | "over-the-shoulder" | Conversation scenes |
| Symmetry | "symmetrical composition" | Stability, formality |
| Golden ratio | "golden ratio composition" | Natural eye guidance |

#### Layer 3: Subject Description Principles
- **Concrete > abstract**: "woman" → "30-year-old Korean woman with short black hair"
- **Include action**: "standing" → "leaning against a wall, reading a book"
- **State the expression**: "smiling softly with closed eyes"
- **Clothing detail**: "wearing a dark navy wool coat"

#### Layer 4: Environment/Background
| Keywords | Effect |
|----------|--------|
| "blurred background, bokeh" | Emphasizes the subject |
| "detailed urban environment" | Urban context |
| "vast empty landscape" | Solitude/freedom |
| "cozy indoor setting" | Warm atmosphere |
| "abstract gradient background" | Minimal, design-oriented |

#### Layer 5: Lighting/Mood
| Keywords | Effect | Suited Scenes |
|----------|--------|---------------|
| "golden hour light" | Warm golden glow | Emotional, hopeful |
| "blue hour" | Cool blue | Quiet, melancholy |
| "dramatic chiaroscuro" | Strong contrast | Tension, conflict |
| "soft diffused light" | Gentle scattered light | Peace, everyday |
| "neon glow" | Neon luminescence | Urban, sci-fi |
| "moonlight" | Moonlight | Mystery, night |
| "overcast, flat lighting" | Cloudy sky | Documentary, everyday |

## Style Consistency Techniques

### Keys to Consistency in Series Work
1. **Fixed prefix**: Pin the same style declaration at the start of every prompt
   ```
   "Soft watercolor illustration style, muted pastel palette,
   Noto Serif Korean typography feel, [scene description]"
   ```

2. **Fixed color palette**: State the color codes
   ```
   "Color palette: dusty rose (#D4A5A5), sage green (#9CAF88),
   cream (#FFF8E7), charcoal (#36454F)"
   ```

3. **Mood anchor**: Unify the emotion/mood keywords
   ```
   "melancholic yet hopeful atmosphere, nostalgic feeling"
   ```

4. **Unified resolution/ratio**: Same specs for all images
   ```
   "--ratio 16:9 --size 2K" (applied consistently)
   ```

## Negative Prompt Patterns

### Universal Negatives
```
"NO text, NO watermark, NO signature, NO border, NO frame"
```

### For Portraits
```
"NO distorted faces, NO extra fingers, NO deformed hands,
NO unnatural proportions, NO uncanny valley"
```

### For Clean Backgrounds
```
"NO cluttered background, NO distracting elements,
NO busy patterns"
```

### Text Control
```
"Text MUST be in Korean: '한글 텍스트'"
(for text-free images) "Absolutely NO text, NO letters, NO words, NO captions"
```

## Emotion-to-Prompt Keyword Mapping

| Emotion | Lighting | Colors | Composition | Extra Keywords |
|---------|----------|--------|-------------|----------------|
| **Hope** | golden hour, warm | Yellow, orange, light blue | Low angle, wide | "ascending", "opening" |
| **Solitude** | blue hour, dim | Blue-gray, navy | Wide, minimal | "isolated figure", "vast space" |
| **Tension** | harsh, chiaroscuro | Red, black | Close-up, tilt | "sharp shadows", "contrast" |
| **Peace** | soft diffused | Pastels, cream | Wide, symmetric | "serene", "still", "gentle" |
| **Sadness** | overcast, rain | Gray, desaturated | Medium, high angle | "rain", "muted", "quiet" |
| **Awe** | backlight, dramatic | Gold, purple | Low angle, wide | "majestic", "awe-inspiring" |
| **Warmth** | candlelight, warm | Amber, cream | Close-up, medium | "cozy", "intimate", "soft" |

## Prompt Templates by Scene Type

### Landscape Establishing
```
"[style] [time of day] [place] landscape. [weather/season].
[foreground element]. [midground element]. [background element].
[lighting]. [mood keywords]. NO text, NO people."
```

### Portrait
```
"[style] [composition] portrait of [subject description].
[expression/action]. [clothing]. [background].
[lighting]. [mood]. [negatives]."
```

### Object/Still Life
```
"[style] [composition] [object description].
[arrangement/composition]. [background/surface].
[lighting: usually soft diffused]. [mood]. NO text."
```

### Concept/Abstract
```
"[style: usually illustration/abstract] visual metaphor for [concept].
[list of visual elements]. [color palette].
[mood]. Clean composition, NO text."
```

## Image Ratio Guide

| Ratio | Use | Description |
|-------|-----|-------------|
| 16:9 | Presentations, banners | Most universal |
| 3:2 | Photos, posters | Natural framing |
| 1:1 | Social profiles, thumbnails | Square |
| 4:5 | Instagram feed | Slightly tall |
| 9:16 | Stories, Reels, vertical banners | Mobile full-screen |
| 21:9 | Cinematic, hero banners | Ultrawide |
