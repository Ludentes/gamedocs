# Player Stories Guidelines - Entertainment Apps

## Purpose & Logic

Player Stories transform traditional user stories by adding **emotional outcomes**, **engagement criteria**, and **retention mechanics**. While user stories focus on functional delivery, player stories ensure each feature contributes to the overall experience and keeps players coming back.

**Core Shift**: From "I want to do X" to "I want to feel Y while doing X"

## Key Sections Structure

### 1. Story Format Evolution
```markdown
## Player Story Format

### Traditional User Story:
As a [user type]
I want to [action]
So that [functional outcome]

### Player Story:
As a [player type with context]
I want to [action with emotional context]
So that [emotional outcome + retention hook]

**Emotional Journey**: [Entry emotion] → [During emotion] → [Exit emotion]
**Engagement Criteria**: [Specific measurable player behavior]
**Retention Impact**: [How this creates return desire]

### 2. Story Components Detailed
```markdown
## Story Components

### PS-001: First Victory Celebration
**Epic**: Onboarding & First Session
**Story Points**: 8 (high complexity due to critical importance)
**Priority**: Must Have (Core Loop)

**As a** first-time player feeling curious but skeptical
**I want to** achieve something meaningful within 60 seconds with spectacular feedback
**So that** I feel immediately competent and want to experience that feeling again

**Emotional Journey**: 
- Entry: Skeptical curiosity ("Is this worth my time?")
- During: Rising excitement ("I'm getting this!")
- Exit: Satisfaction and pride ("I'm good at this!")

**Engagement Criteria**:
- ✅ 80% of players complete first victory
- ✅ Average time to first victory: 30-60 seconds
- ✅ 50% immediately attempt second challenge
- ✅ Positive sentiment in exit survey > 85%

**Retention Impact**:
- Creates "I'm good at this" self-perception
- Establishes dopamine reward pattern
- Sets expectation for future successes

**Implementation Notes**:
- Victory feedback must be multimodal (visual + audio + haptic)
- Difficulty secretly adjusted if player struggles
- Celebration scales to match effort required

**Failure Scenarios**:
- If player fails 3x: Provide subtle assistance
- If player quits before victory: Show "So close!" message
- If device capabilities limited: Ensure visual feedback alone is sufficient
```

### 3. Epic Organization (Game-Centric)
```markdown
## Epic Structure for Player Stories

### Epic 1: Discovery & Onboarding
**Theme**: Converting skeptics to believers
**Stories**: First launch, first play, first success, first return
**Success Metric**: D1 retention > 40%

### Epic 2: Core Loop Mastery
**Theme**: Building competence and flow
**Stories**: Skill development, challenge progression, power-up discovery
**Success Metric**: Average session > 5 minutes

### Epic 3: Investment & Progression
**Theme**: Creating ownership and investment
**Stories**: Unlock systems, collection mechanics, achievement hunting
**Success Metric**: D7 retention > 25%

### Epic 4: Social & Competition
**Theme**: Connecting with others
**Stories**: Leaderboards, challenges, sharing, collaboration
**Success Metric**: Social actions per user > 0.5

### Epic 5: Monetization & Value Exchange
**Theme**: Fair value for money/time
**Stories**: First purchase, subscription value, cosmetic desires
**Success Metric**: 5% conversion rate
```

### 4. Acceptance Criteria Evolution
```markdown
## Acceptance Criteria for Player Stories

### Traditional Acceptance Criteria:
- System displays score
- Score updates when points earned
- Score persists between sessions

### Player Story Acceptance Criteria:

**Functional Criteria**:
- Score displayed prominently with animation
- Real-time update with celebration effects
- Progressive celebration intensity based on achievement

**Emotional Criteria**:
- Player feels achievement (measured via reaction time)
- Celebration doesn't interrupt flow
- Feedback proportional to accomplishment

**Engagement Criteria**:
- 90% of players notice score increase
- 60% check high score comparison
- 30% screenshot/share high scores

**Retention Criteria**:
- Score display motivates "one more try" (70% continue after personal best)
- Creates competitive desire (40% check leaderboard)
- Drives return visits (notification about beaten score = 50% return rate)
```

### 5. Story Point Estimation Factors
```markdown
## Story Point Estimation for Player Stories

### Additional Complexity Factors:

**Emotional Complexity**:
- Single emotion: +0 points
- Emotional transition: +1 point
- Complex emotional arc: +2 points

**Retention Risk**:
- Low impact on retention: +0 points
- Medium impact: +1 point
- Critical retention moment: +3 points

**Balancing Complexity**:
- Simple parameter tweak: +1 point
- Requires playtesting: +2 points
- Needs extensive balancing: +3 points

**Polish Requirements**:
- Basic functional: +0 points
- Needs special effects: +1 point
- Requires custom art/sound: +2 points

### Example:
Base story: 3 points (standard feature)
+ Emotional complexity: +2 (frustration to joy arc)
+ Retention risk: +3 (first-time user experience)
+ Balancing: +2 (needs playtesting)
+ Polish: +2 (custom celebration effects)
= Total: 12 story points
```

### 6. MDA Mapping for Stories
```markdown
## MDA Mapping for Each Story

### Example: Daily Login Reward Story

**Mechanic** (What we implement):
- Server tracks consecutive login days
- Reward table with escalating values
- Reset conditions for streak breaks

**Dynamic** (Player behavior):
- Players adjust real-life schedule to maintain streak
- Anxiety about breaking streak
- Social comparison of streak lengths

**Aesthetic** (Emotional outcome):
- Commitment feeling from investment
- Anticipation of next reward
- Loss aversion from potential streak break
- Pride in long streaks

**Story Success Metrics**:
- Mechanic: System works correctly (100% accuracy)
- Dynamic: Daily active users increase (>30%)
- Aesthetic: Player satisfaction with system (>70%)
```

### 7. Anti-Patterns to Avoid
```markdown
## Player Story Anti-Patterns

### ❌ The Feature Story
**Bad**: "As a player, I want a settings menu"
**Good**: "As a player who gets interrupted often, I want to quickly mute/pause so that I can seamlessly handle real life and return to playing"

### ❌ The Copycat Story
**Bad**: "As a player, I want battle passes like Fortnite"
**Good**: "As a casual player with limited time, I want predictable rewards for consistent play so that I feel my time investment is valued"

### ❌ The Punishment Story
**Bad**: "As a player, I want to be penalized for mistakes"
**Good**: "As a player learning the game, I want clear feedback on suboptimal choices so that I can improve while maintaining fun"

### ❌ The Grind Story
**Bad**: "As a player, I want to repeat content for resources"
**Good**: "As a player seeking mastery, I want varied challenges that reward practice so that repetition feels purposeful"
```

## Story Prioritization Framework

### Must Have (Core Experience)
- Stories defining the basic fun
- Without these, no retention possible
- Usually 20% of stories, 80% of initial experience

### Should Have (Retention Layer)
- Stories that keep players coming back
- Without these, high D1 to D7 churn
- Usually 30% of stories

### Could Have (Delight Layer)
- Stories that differentiate from competitors
- Without these, generic experience
- Usually 30% of stories

### Won't Have (Scope Control)
- Explicitly excluded stories
- Document why (complexity, ethics, focus)
- Usually 20% of initial ideas

## Difference from Business User Stories

| Business User Story | Player Story |
|-------------------|--------------|
| Functional outcome | Emotional outcome |
| Task completion | Experience creation |
| Acceptance = Works | Acceptance = Feels right |
| Points for complexity | Points for experience impact |
| User value | Player enjoyment |
| Efficiency metrics | Engagement metrics |
| Done when shipped | Done when polished |

## Story Template Examples

### Onboarding Story
```markdown
**As a** skeptical first-time player with only 5 minutes
**I want to** understand and enjoy the core mechanic immediately
**So that** I feel smart for "getting it" and curious about what's next

**Emotional Journey**: Confusion → Understanding → Mastery → Curiosity
**Engagement Criteria**: 80% reach minute 2, 60% reach minute 5
**Retention Impact**: Creates "I understand this" foundation for return
```

### Progression Story
```markdown
**As an** invested player seeking goals
**I want to** work toward meaningful unlocks with visible progress
**So that** I feel my time investment has tangible rewards

**Emotional Journey**: Desire → Effort → Anticipation → Satisfaction
**Engagement Criteria**: 70% have active goal, 40% complete within week
**Retention Impact**: Creates medium-term retention goal
```

### Social Story
```markdown
**As a** competitive player with friends who play
**I want to** compare progress without direct confrontation
**So that** I feel motivated by friendly rivalry without stress

**Emotional Journey**: Curiosity → Comparison → Determination
**Engagement Criteria**: 30% check leaderboard, 10% share scores
**Retention Impact**: Creates social obligation to maintain position
```

### Monetization Story
```markdown
**As a** engaged player who values the experience
**I want to** support developers while getting fair value
**So that** I feel good about spending without regret

**Emotional Journey**: Consideration → Decision → Satisfaction
**Engagement Criteria**: 5% conversion, <1% refund rate
**Retention Impact**: Investment increases commitment to continue
```

## Story Validation Checklist

- [ ] Includes emotional context and journey
- [ ] Defines clear engagement metrics
- [ ] Links to retention/monetization impact
- [ ] Maps to MDA framework
- [ ] Avoids dark patterns or exploitation
- [ ] Respects player time and money
- [ ] Creates positive emotional outcomes
- [ ] Considers failure/frustration scenarios
- [ ] Aligns with target player profiles
- [ ] Contributes to core loop or retention

## Story Dependencies Map

```
First Play Story → First Success Story
                 ↓
         Core Loop Mastery Story
                 ↓
        Progress Visible Story ←→ Social Comparison Story
                 ↓
        Investment Decision Story
                 ↓
        Long-term Retention Story
```

Each story should clearly identify:
- **Prerequisite stories**: What must exist first
- **Dependent stories**: What this enables
- **Conflicting stories**: What this might break

## Success Metrics Hierarchy

**Story Level**: Immediate behavioral outcome
**Epic Level**: Session or daily behavior change
**Project Level**: Retention and monetization impact

Example:
- **Story**: 80% complete tutorial
- **Epic**: 40% D1 retention from onboarding
- **Project**: 25% D30 retention overall