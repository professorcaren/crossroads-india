# Crossroads: India 1790–1947

**Interactive history games exploring colonial India through impossible choices**

🎮 **Play live:** [professorcaren.github.io/crossroads-india](https://professorcaren.github.io/crossroads-india/)

---

## Overview

Crossroads is a collection of browser-based educational games designed for SOCI 274 (Sociology of South Asia). Each game places students in a historical "impossible choice" scenario from Indian colonial and independence history, where structural constraints make every decision a trade-off between competing values.

**Core pedagogical principle:** These games don't teach *what to think* about colonialism and independence. They teach students to *inhabit the constraints* faced by historical actors—from princely rulers to colonial administrators to nationalist organizers—and to understand why outcomes emerged from structure, not just from individual moral choices.

**Technical architecture:** Pure static HTML5, CSS3, and vanilla JavaScript. No build system, no npm, no frameworks. Each game runs entirely in the browser and can be hosted on any static file server.

---

## The Games

### 🟢 Live Games (Playable Now)

#### 1. The Last Maharaja: Survival 1790–1857
**[Play](https://professorcaren.github.io/crossroads-india/last-maharaja/) • [Design Doc](last-maharaja/idea.md)**

**Historical context:** The gradual annexation of Indian princely states by the East India Company through subsidiary alliances, the Doctrine of Lapse, and financial dependency—culminating in the 1857 Rebellion.

**You play as:** A Maharaja of a fictional composite princely state, trying to survive 67 years of mounting British pressure.

**Core mechanic:** **The Iron Triangle**—Three stats (Treasury, British Favor, People's Loyalty) form an impossible balancing act where raising one typically lowers another. Survival requires navigating treaties, loans, cultural reforms, and political pressure without any stat reaching zero.

**What students learn:**
- Why princely states declined through financial dependency and legal manipulation, not dramatic conquest
- The impossible position of indigenous rulers in asymmetric power relationships
- How agency operates within structural constraints
- The long arc of grievances leading to 1857

**Implementation:**
- **Game engine:** Event-driven state machine with dynamic event deck (8 anchor events + randomized pool)
- **Advisor system:** Six distinct NPC voices (Dewan, Senapati, Raj Guru, Seth, Gupta-char, British Resident) frame events from different perspectives
- **File:** `last-maharaja/script.js` (~900 lines) contains all game logic and event definitions
- **Stats tracking:** Treasury (0–100), British Favor (0–100), Loyalty (0–100), Year (1790–1857)
- **Win/loss:** Immediate defeat if any stat reaches 0; survival victory if you reach 1857
- **Visual design:** Mughal court elegance—deep jewel tones, gold accents, Cinzel serif headers

---

#### 2. Divide and Rule: The Bengal Partition Crisis of 1905
**[Play](https://professorcaren.github.io/crossroads-india/bengal1905/static/) • [Design Doc](bengal1905/idea.md)**

**Historical context:** Lord Curzon's 1905 partition of Bengal into Hindu-majority and Muslim-majority provinces triggered the Swadeshi boycott movement, mass nationalism, and revolutionary violence. The partition was annulled in 1911, but the political forces it unleashed never subsided.

**You play as:** The Viceroy's private secretary in Calcutta, managing the colonial response to growing resistance.

**Core mechanic:** **Dispatch Cycles**—Each turn presents a historical briefing and 4–6 response options. Four core stats (Legitimacy, Local Stability, Swadeshi Momentum, Reputation) create competing pressures where crackdowns may restore order but accelerate the boycott movement.

**What students learn:**
- "Divide and rule" as concrete administrative strategy with identifiable authors and consequences
- The colonial administrator's perspective and decision-making under pressure
- How social movements grow in response to specific policy failures
- The moderate-radical split in nationalist movements
- Unintended consequences of imperial policy

**Implementation:**
- **Game engine:** Scene graph with conditional variants and option sets based on flag state
- **Content separation:** `content.js` holds all narrative text, scenes, and events; `index.html` contains game engine
- **Stats:** Legitimacy (0–100), Local Stability (0–100), Swadeshi Momentum (0–100, higher is worse), Reputation (0–100)
- **Telegraph overlay:** Atmospheric narrative interludes between decisions with rotating dispatch scenes
- **Glossary system:** Auto-detects historical terms (Section 144, swadeshi, etc.) and provides hover tooltips
- **Visual design:** Colonial bureaucracy—parchment tones, navy headers, copper accents, Crimson Pro + Playfair Display fonts

**Enhanced features (Feb 2024):**
- **localStorage save/load:** Auto-saves after every turn, prompts to continue on page refresh
- **Decision log:** Full history with turn numbers, dates, choice labels, stat effects, and flags
- **Keyboard shortcuts:** 1-5 for options, H for history, R for restart, Escape to close panels
- **Enhanced epilogue:** Connects game outcome to 1911 partition annulment with historical context
- **Export system:** Download transcript as TXT/JSON or copy to clipboard
- **Historical notes:** Contextual educational panels triggered on scene entry or specific choices
- **Trend visualization:** SVG line charts showing last 10 turns of stat evolution
- **Micro-events:** 12 atmospheric flavor texts (10-15% frequency) that inject historical texture

---

#### 3. The Censor's Redaction Desk — 1919
**[Play](https://professorcaren.github.io/crossroads-india/redaction-desk/) • [Design Doc](redaction-desk/idea.md)**

**Historical context:** The 1919 Rowlatt Acts made wartime emergency powers permanent. After the Jallianwala Bagh massacre, the colonial government censored press coverage. Nationalist editors faced an impossible choice: publish the truth and risk confiscation, or self-censor and lose credibility.

**You play as:** A nationalist newspaper editor based in Lahore, deciding word-by-word what can be printed.

**Core mechanic:** **Interactive Redaction**—Each dispatch contains highlighted phrases that the British censor would flag as seditious. Click to redact phrases before printing. Every redaction lowers Truth (reader credibility); every inflammatory phrase you publish raises Risk (government reprisal).

**What students learn:**
- The mechanics of press censorship—specific legal tools and how they worked in practice
- The editor's dilemma: truth has a cost, silence has a cost, there is no safe choice
- Why specific words ("martyr," "atrocity," "defenseless") were dangerous to colonial authority
- Individual courage: real editors lost presses, went to jail, were deported

**Implementation:**
- **Game engine:** `game.js` handles state management, phrase selection, and meter calculations
- **Content:** `content.js` contains 9 historical dispatches with marked phrases and risk/truth values
- **Phrase system:** Each dispatch has `{curly-brace}` marked phrases with individual risk/truth impacts
- **Meters:** Truth (starts 100, blue, must stay high), Risk (starts 0, red, must stay low)
- **Outcome stamps:** APPROVED/CAUTION/WARNING verdict after each dispatch
- **Visual design:** Walnut desk workspace—dark wood grain, newsprint paper, Courier Prime typewriter font, physical stamp animations

---

### 🔵 Concept Games (Design Complete, Not Yet Implemented)

#### 4. The Salt March: Logistics of Nonviolence, 1930
**[Design Doc](salt-march-logistics/idea.md)**

**Historical context:** Gandhi's 240-mile march to Dandi to break the British salt monopoly was a media event and logistics operation of extraordinary sophistication, planned for months with supply chains, advance teams, and contingency plans.

**You play as:** A senior organizer in Gandhi's inner circle, making the plan work.

**Core mechanic:** **Oregon Trail Lite**—Linear journey through village stops with resource allocation decisions. Manage water/supplies, volunteers, press coverage, and discipline across 24 days. Not about *what to believe* but *how to execute*.

**Proposed implementation:**
- Map-based journey with village nodes
- Dashboard: Followers, Morale, Global Awareness, Days Remaining
- Each stop: 2-3 logistical choices (speed vs. rest, advance teams vs. group cohesion, wait for press vs. maintain schedule)
- Scoring: Followers at Dandi, Global Awareness, Morale, Incidents (with historical comparison)
- Visual: Earthy and sunlit—saffron, khadi white, dusty ochre, bright Gujarat aesthetic

---

#### 5. The Pact: Gandhi vs. Ambedkar, 1932
**[Design Doc](the-pact/idea.md)**

**Historical context:** In 1932, Gandhi fasted unto death to force Dr. B.R. Ambedkar to give up separate electorates for Dalits. The five-day negotiation produced the Poona Pact—Ambedkar surrendered independent political power to save Gandhi's life. He later called it "a pistol held at my head."

**You play as:** Tej Bahadur Sapru (or composite mediator)—the person in the room with no power and all the responsibility.

**Core mechanic:** **The Vitality Clock**—Gandhi's health (0–100) decreases every turn, accelerating as he weakens. Shuttle between Yerwada Jail (Gandhi) and Bombay (Ambedkar), building trust, applying pressure, drafting proposals. You have ~10-15 actions across 5 days before the clock runs out.

**Proposed implementation:**
- Two-room structure (Yerwada/Bombay) with distinct visual environments
- Action deck: Visit, invoke press, mobilize allies, present proposal, private conversation
- Hidden stats: Gandhi's Trust, Ambedkar's Trust, Ambedkar's Resistance, Public Mood
- Proposal system: 3 components (seats, mechanism, duration) evaluated against positions
- Endings: The Pact (historical), The Walkout, The Capitulation, The Breakthrough (ahistorical)
- Visual: Stark and claustrophobic—charcoal, ash white, deep red vitality bar

---

#### 6. Two Flags: The Muslim League, 1937–1946
**[Design Doc](two-flags/idea.md)**

**Historical context:** In 1937, the Muslim League won only 109 out of 482 reserved Muslim seats. In 1946, it won every single one. This nine-year transformation—from elite club to mass movement demanding Pakistan—was the result of political organizing, not inevitability.

**You play as:** A Muslim League organizer in United Provinces, building the movement from the ground up.

**Core mechanic:** **Rhetoric and Coalition**—Choose how to frame the League's message at each political moment. Each framing appeals to some constituencies (landlords, urban professionals, ulema, students, rural masses, provincial politicians) and alienates others. Your accumulated commitments form a **platform** that constrains future choices—creating path dependency where early messages lock in later outcomes.

**Proposed implementation:**
- Six chapters (1937–1946), each a historical turning point
- Platform document grows visibly on screen
- Constituency support bars (0–100) for 6 groups
- Electoral results calculated from weighted constituency support
- Ending: Reflection screen showing platform, coalition, contradictions, and historical epilogue
- Visual: Teal and marble—cool, deliberate, modern campaign headquarters aesthetic

---

## Educational Philosophy

### Why "Impossible Choices"?

Traditional educational games often present historical decisions as right/wrong binaries. Crossroads games deliberately avoid this by creating **structural dilemmas** where:

1. **Every choice has costs:** Raising one stat typically lowers another
2. **Constraints are systemic:** The "best" choice is still deeply flawed
3. **Outcomes emerge from structure:** Individual moral character matters less than institutional position
4. **There are no purely "good" endings:** Even survival comes with hidden long-term costs

This design forces students to engage with **historical materialism**—the idea that outcomes are shaped by structural forces, not just individual agency.

### Learning Outcomes Across the Series

By playing multiple games, students develop:

- **Multiperspectival historical understanding:** Play as a princely ruler, colonial administrator, nationalist editor, Gandhian organizer, Dalit advocate, and Muslim League builder
- **Systems thinking:** Recognize how decisions create feedback loops and path dependencies
- **Empathy within critique:** Understand actors' constraints while still critiquing the systems they upheld
- **Historical contingency:** Realize that outcomes weren't inevitable—specific choices mattered

### Classroom Integration

These games work best as **experiential case studies** that complement (not replace) readings and lectures:

1. **Pre-play:** Assign historical background reading
2. **Play:** Students play individually or in small groups (30-60 min per game)
3. **Debrief:** Class discussion comparing decisions, outcomes, and what was learned
4. **Reflection:** Written assignment connecting game experience to course themes

The enhanced Bengal 1905 features (decision log, export, historical notes) specifically support classroom use:
- **Decision log:** Review entire decision chain with stat effects
- **Export:** Download transcript for written reflections or class discussion
- **Historical notes:** Contextual primary source information reinforces educational goals

---

## Technical Architecture

### Design Principles

**Pure static architecture:** No build system, no npm, no frameworks, no external dependencies. This ensures:
- **Permanence:** Games won't break when libraries/frameworks are deprecated
- **Accessibility:** Any browser can play, no installation required
- **Simplicity:** Students and educators can read/modify the source without specialized tools
- **Hosting:** Deploy to any static file host (GitHub Pages, Netlify, university servers)

**Content separation:** Each game separates narrative content from game engine:
- Content files: Pure data (scenes, events, options, effects, narrative text)
- Engine files: Pure logic (state management, rendering, stat calculations)
- This enables non-programmers to modify narrative content without touching game logic

**Progressive enhancement:**
- Core gameplay works without localStorage, JavaScript modules, or modern APIs
- Enhanced features (save/load, charts, export) gracefully degrade if unavailable
- Mobile-responsive by default

### Common Patterns

All games share architectural patterns:

```javascript
// State object
let gameState = {
  // Core stats (varies by game)
  stat1: 50,
  stat2: 50,

  // Metadata
  date: '1905-08-12',
  version: 'v2.3.0',

  // History
  history: [],
  flags: [],

  // Game status
  game_status: { status: 'ongoing', reason: '', message: '' }
};

// Turn advancement
function advanceTurn(choiceId) {
  // 1. Find chosen option
  // 2. Apply stat effects
  // 3. Update flags
  // 4. Record history
  // 5. Advance to next scene/event
  // 6. Check win/loss conditions
  // 7. Auto-save (if implemented)
  // 8. Return new scene data
}

// Rendering
function renderTurn(data) {
  // Update narrative text
  // Refresh stat displays
  // Populate option buttons
  // Scroll to top
}
```

**Conditional content system:**
```javascript
// Scenes with variants based on game state
scene: {
  variants: [
    { requires_flags: ['hardline'], narration: '...' },
    { requires_flags: ['moderate'], narration: '...' },
    { narration: '...' } // default
  ],
  options: [
    {
      id: 'choice1',
      label: 'Do X',
      effects: { stat1: +5, stat2: -3 },
      set_flags: ['flag_x'],
      next: 'next_scene_id'
    }
  ]
}
```

### File Structure

Each game follows a consistent structure:

```
game-name/
├── index.html          # Entry point with game engine
├── content.js          # Story content, scenes, events
├── styles.css          # All styling
├── idea.md             # Design documentation
└── assets/             # Images, fonts (if any)
```

**Bengal 1905 enhanced structure:**
```
bengal1905/
├── static/
│   ├── index.html     # Game engine + all enhanced features
│   ├── content.js     # Story graph, micro-events, historical notes
│   └── styles.css     # Colonial bureaucracy aesthetic + feature styling
└── idea.md
```

### Browser Compatibility

- **Minimum:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Required APIs:** localStorage (for save/load), Clipboard API (for export), SVG (for charts)
- **Fonts:** Google Fonts via CDN (Cinzel, Lato, Crimson Pro, Playfair Display, Courier Prime, Special Elite)

---

## Development & Deployment

### Running Locally

No server required—just open any game's `index.html` in a browser:

```bash
# Clone the repository
git clone https://github.com/professorcaren/crossroads-india.git
cd crossroads-india

# Open a game
open last-maharaja/index.html
open bengal1905/static/index.html
open redaction-desk/index.html
```

### Making Changes

1. **Modify narrative content:** Edit `content.js` files
2. **Modify game logic:** Edit `index.html` (or `script.js` for Last Maharaja)
3. **Modify styling:** Edit `styles.css`
4. **Test:** Refresh browser and play through affected sections

### Deploying

**GitHub Pages (current setup):**
```bash
git add .
git commit -m "Update game content"
git push origin main
# Changes go live automatically at professorcaren.github.io/crossroads-india/
```

**Alternative hosts:**
- Upload entire directory to any web host
- Use Netlify, Vercel, or similar static hosts
- Host on university servers

### Adding New Games

To implement one of the concept games:

1. Create new directory: `game-name/`
2. Copy structure from existing game (closest mechanic match)
3. Implement game engine based on design doc
4. Populate content from historical sources
5. Test thoroughly (manual playthrough is the validation method)
6. Update hub page `index.html` to link to new game

---

## Version History

### v2.3.0 (February 2024) - Bengal 1905 Enhancements
- localStorage auto-save with version checking
- Decision log with comprehensive history tracking
- Keyboard shortcuts (1-5, H, R, Escape)
- Enhanced victory epilogue with 1911 historical context
- Decision export (TXT, JSON, clipboard)
- Historical note panels with contextual education
- Stats trend visualization with SVG charts
- Random micro-events for atmospheric texture

### v2.0.0 (February 2024) - Initial Release
- Last Maharaja (complete)
- Bengal 1905 (core game complete)
- Redaction Desk (complete)
- Concept documentation for Salt March, The Pact, Two Flags
- Hub page with timeline navigation

---

## Credits & License

**Design & Implementation:** Created for SOCI 274 (Sociology of South Asia)

**Historical Consultation:** Design documents incorporate scholarship from:
- Sumit Sarkar, *The Swadeshi Movement in Bengal*
- Ayesha Jalal, *The Sole Spokesman*
- Christophe Jaffrelot, *Dr. Ambedkar and Untouchability*
- Thomas R. Metcalf, *Ideologies of the Raj*

**Educational Philosophy:** Influenced by:
- Reacting to the Past (historical role-playing pedagogy)
- Humanities gaming (PeaceMaker, 1979 Revolution, Papers Please)
- Critical pedagogy (Paolo Freire)

**Technical Acknowledgments:**
- No external libraries used (pure vanilla JS/CSS/HTML)
- Fonts: Google Fonts (open source)
- Enhancement implementation: Claude Sonnet 4.5

**License:** MIT License (see LICENSE file)

---

## Contributing

Contributions welcome, especially:
- Historical accuracy improvements (with citations)
- Additional micro-events for Bengal 1905
- Accessibility enhancements
- Implementation of concept games

Please open an issue before starting major work to discuss approach.

---

## Contact

For questions about classroom use, historical accuracy, or technical implementation, open an issue on GitHub.

**Repository:** https://github.com/professorcaren/crossroads-india
**Live games:** https://professorcaren.github.io/crossroads-india/
