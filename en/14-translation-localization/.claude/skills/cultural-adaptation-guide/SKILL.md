---
name: cultural-adaptation-guide
description: "A cultural adaptation guide for localization. A localizer extension skill providing cultural dimensions for major markets (Japan, China, US, Europe), color/number/gesture taboos, date/currency/measurement conversion, and idiom substitution strategies. Use when cultural context conversion is needed — 'cultural adaptation,' 'localization guide,' 'taboo expressions,' 'date formats,' 'cultural differences,' 'idiom translation,' and similar requests. Note: performing the translation itself or calculating quality scores is outside this skill's scope."
---

# Cultural Adaptation Guide — Cultural Adaptation & Localization Reference

The market-specific cultural dimensions, format conversions, and taboo reference the localizer agent applies during localization.

## Target Agents

`localizer` — applies this skill's cultural adaptation knowledge directly to localization work.

## Format Conversion Matrix by Market

### Date/Time
| Market | Date Format | Time | Week Starts | Example |
|--------|-------------|------|-------------|---------|
| Korea | YYYY년 MM월 DD일 / YYYY.MM.DD | 24h (AM/PM also used) | Sunday | 2025년 3월 15일 |
| Japan | YYYY年MM月DD日 | 24h | Sunday | 2025年3月15日 |
| China | YYYY年MM月DD日 | 24h | Monday | 2025年3月15日 |
| US | MM/DD/YYYY | 12h (AM/PM) | Sunday | 03/15/2025 |
| UK | DD/MM/YYYY | 24h | Monday | 15/03/2025 |
| Germany | DD.MM.YYYY | 24h | Monday | 15.03.2025 |

### Numbers/Currency
| Market | Thousands | Decimal | Currency Symbol | Position | Example |
|--------|-----------|---------|-----------------|----------|---------|
| Korea | , | . | ₩ | before | ₩1,234,567 |
| Japan | , | . | ¥ / 円 | before | ¥1,234,567 |
| US | , | . | $ | before | $1,234.56 |
| Germany | . | , | € | after (space) | 1.234,56 € |
| France | (space) | , | € | after (space) | 1 234,56 € |

### Units of Measurement
| Market | Distance | Weight | Temperature | Paper Size |
|--------|----------|--------|-------------|------------|
| Korea/Japan/Europe | km, m | kg, g | °C | A4 |
| US | mi, ft, in | lb, oz | °F | Letter |
| UK | mi (roads), m (official) | kg (official), st/lb (everyday) | °C | A4 |

### Address Formats
| Market | Order | Example |
|--------|-------|---------|
| Korea | Postal code → province/city → district → street → detail | 06164 Seoul, Gangnam-gu, Teheran-ro |
| Japan | 〒postal code → prefecture → municipality → block | 〒100-0001 東京都千代田区 |
| US | Detail → city, state abbr. + ZIP | 123 Main St, San Francisco, CA 94105 |

## Adaptation Strategies by Cultural Dimension

### Using Hofstede's Cultural Dimensions

| Dimension | High-Scoring Markets | Low-Scoring Markets | Content Adaptation |
|-----------|---------------------|--------------------|--------------------|
| **Power Distance** | Korea, Japan, China | US, Nordics | High: strengthen honorifics; Low: casual tone |
| **Individualism** | US, Australia, UK | Korea, Japan, China | Individual: "your success"; Collective: "our team's achievement" |
| **Uncertainty Avoidance** | Japan, Korea, Germany | US, UK, India | High: emphasize detailed specs/warranty; Low: emphasize innovation/adventure |
| **Long-Term Orientation** | Korea, Japan, China | US, UK | Long: "10 years of trust"; Short: "right now" |

## Color/Number/Image Taboos

### Color Meaning Differences
| Color | Korea | Japan | China | West |
|-------|-------|-------|-------|------|
| Red | Passion, danger | Celebration, power | Luck, prosperity | Danger, love |
| White | Purity, mourning | Purity, mourning | Funerals, grief | Purity, weddings |
| Yellow | Royalty, caution | Courage | Royalty, pornography (slang) | Happiness, caution |
| Green | Nature, growth | Nature, eternity | Health, infidelity | Nature, environment |
| Black | Formality, death | Formality, mystery | Darkness, evil | Formality, luxury |

### Number Taboos
| Market | Unlucky Numbers | Lucky Numbers | Application |
|--------|----------------|---------------|-------------|
| Korea | 4 (死) | 3, 7, 8 | Avoid 4 in prices/packages |
| Japan | 4 (死), 9 (苦) | 7, 8 | Hotel floors, product numbers |
| China | 4 (死) | 6, 8 (發), 9 | Prices like 888, phone numbers |
| West | 13 | 7 | Skipping the 13th floor |

## Idiom/Metaphor Substitution Strategy

### Substitution Principles
1. **Equivalent idiom exists** → Replace with the culture's equivalent expression
2. **No equivalent + transparent meaning** → Translate the meaning plainly
3. **No equivalent + culture-specific** → Keep the source + parenthetical explanation

### Common English Idiom Substitutions

| English Source | Korean | Japanese | Literal Translation (forbidden) |
|----------------|--------|----------|--------------------------------|
| "piece of cake" | "식은 죽 먹기" | "朝飯前" | "a slice of cake" |
| "break the ice" | "분위기를 풀다" | "場を和ませる" | "breaking ice" |
| "ball is in your court" | "이제 네 차례야" | "あなた次第です" | "ball in your court" |
| "think outside the box" | "고정관념을 깨다" | "既成概念にとらわれない" | "thinking outside a box" |
| "hit the nail on the head" | "정곡을 찌르다" | "図星を指す" | "hitting a nail's head" |

## Text Expansion/Contraction Factors

Text length changes must be reflected in UI design.

| Source Language | Target Language | Expansion | Notes |
|-----------------|-----------------|-----------|-------|
| English | Korean | +10–15% | Hangul syllable structure |
| English | Japanese | -10–20% | Kanji compression |
| English | Chinese | -20–30% | High density of hanzi |
| English | German | +20–35% | Compound words (Zusammensetzung) |
| English | French | +15–25% | Articles, prepositions |
| English | Arabic | +25% | Note RTL direction |

## RTL (Right-to-Left) Language Checklist

When localizing into RTL languages such as Arabic, Hebrew, Persian:

- [ ] Text direction: switch to RTL
- [ ] Layout mirroring: flip left→right placement to right→left
- [ ] Icons: mirror directional icons (arrows, play buttons)
- [ ] Numbers: keep Arabic numerals LTR (bidirectional text)
- [ ] Progress bars: right→left direction
- [ ] Scrolling: reverse navigation direction

## Do Not Translate (DNT) Rules

| Type | Examples | Rule |
|------|----------|------|
| Brand names | Apple, Samsung, Google | Keep source |
| Product names | iPhone, Galaxy, Chrome | Keep source |
| Technical terms | API, SDK, OAuth | Keep source (parenthetical explanation if needed) |
| Code/variables | `{username}`, `%d` | Never change |
| URLs/emails | https://..., info@... | Replace if a local URL exists |
| Legal names | GDPR, CCPA | Keep source + local name alongside |
