# Fortnite Zero Build AI Tutor: Evaluation Framework

This document defines the core player-experience dimensions that the AI Tutor will use to analyze gameplay, annotate moments, and generate critiques. These dimensions focus on gameplay quality, player agency, and learning opportunities rather than competitive metrics.

---

## 1. Situational Clarity

**Description:** The player's ability to understand and process the current game state, including their position, nearby threats, available resources, and environmental context.

**Why it matters:** Clarity is fundamental to player agency. When players can't understand what's happening, they make decisions based on confusion rather than strategy. Good clarity allows players to learn from their mistakes and make informed choices. Poor clarity leads to frustration and reduces the game's teachability.

**Observable signals:**
- Player stops moving or moves erratically when multiple events occur simultaneously
- Crosshair placement suggests uncertainty (wandering, not tracking potential threat locations)
- Player fails to notice nearby audio cues or visual indicators (gunfire, footsteps, vehicle sounds)
- Player checks map/inventory repeatedly during high-pressure moments (information overload)
- Player reacts late to obvious threats (enemy in line of sight, storm approaching)
- Player makes decisions that suggest misunderstanding of game state (rotating into storm, ignoring nearby cover)

---

## 2. Decision Agency

**Description:** The extent to which the player has meaningful choices available and the ability to execute them effectively. This includes tactical options (fight/flight/positioning), resource allocation, and strategic planning.

**Why it matters:** Agency is core to player engagement and skill development. Players need to feel their decisions matter and that they have multiple viable paths forward. When agency is low (e.g., forced into unwinnable situations, no viable escape routes), players feel trapped rather than challenged. High agency allows players to experiment, learn, and develop personal playstyles.

**Observable signals:**
- Player has multiple viable options but chooses one decisively (shows awareness of alternatives)
- Player changes strategy mid-engagement when initial approach fails (adaptive decision-making)
- Player is forced into situations with no apparent alternatives (low agency moments)
- Player makes proactive choices rather than purely reactive ones (rotating early, positioning for advantage)
- Player uses available tools/items to create new options (mobility items, consumables, environmental features)
- Player appears "stuck" with only one apparent course of action (indicates low agency)

---

## 3. Engagement Pacing

**Description:** The rhythm and intensity of player interactions, including the balance between high-tension moments (combat, rotations) and lower-intensity periods (looting, planning, movement).

**Why it matters:** Pacing affects player fatigue, learning retention, and overall enjoyment. Constant high-intensity gameplay leads to burnout and reduces the ability to process and learn from experiences. Too much downtime can feel boring. Well-paced gameplay allows players to recover, plan, and reflect between intense moments, improving both enjoyment and skill development.

**Observable signals:**
- Extended periods without meaningful decisions or interactions (downtime)
- Rapid succession of high-stakes encounters without recovery time (pacing overload)
- Player appears to rush through looting/planning phases (may indicate pacing issues)
- Natural breathing room between engagements (good pacing)
- Player uses quiet moments effectively (healing, repositioning, planning next move)
- Abrupt transitions from calm to intense situations (may indicate pacing problems)

---

## 4. Resource Balance

**Description:** The player's management of consumable resources (ammo, health items, shields, mobility items) relative to their needs and the game's demands. This includes both having adequate resources and using them appropriately.

**Why it matters:** Resource balance directly impacts player agency and decision-making. When resources are too scarce, players feel constrained and may avoid engagements. When resources are too abundant, meaningful decisions about resource use disappear. Proper resource management creates interesting trade-offs and teaches players to prioritize and plan ahead.

**Observable signals:**
- Player runs out of critical resources at inopportune moments (ammo, heals)
- Player hoards resources unnecessarily when they could be used advantageously
- Player makes suboptimal resource use decisions (wasting heals, using mobility items inefficiently)
- Player successfully manages resources across multiple engagements (good balance)
- Player is forced to disengage or avoid fights due to resource scarcity
- Player uses resources proactively to create advantages (pre-healing, mobility for positioning)

---

## 5. Spatial Positioning

**Description:** The player's use of the map, terrain, and environmental features to gain advantages, avoid threats, and control engagements. This includes understanding high/low ground, cover, sightlines, and rotation paths.

**Why it matters:** Positioning is fundamental to Zero Build gameplay since players can't create cover. Good positioning provides natural advantages and creates opportunities. Poor positioning leads to unavoidable deaths and reduces player agency. Understanding positioning helps players make better decisions and feel more in control of outcomes.

**Observable signals:**
- Player uses natural cover effectively (rocks, trees, structures, terrain)
- Player takes high ground when available and advantageous
- Player positions to control sightlines and limit exposure
- Player rotates through open areas without cover (poor positioning)
- Player gets caught in unfavorable positions with no escape (positioning failure)
- Player uses terrain to break line of sight and reset engagements
- Player anticipates zone movement and positions accordingly

---

## 6. Adaptive Response

**Description:** The player's ability to recognize when their current approach isn't working and adjust their strategy, tactics, or execution in response to changing circumstances.

**Why it matters:** Adaptability is crucial for learning and improvement. Players who can recognize and respond to feedback (both from the game and from their own performance) improve faster. Rigid playstyles that don't adapt to situations reduce player agency and learning opportunities. Good adaptation shows the player is processing information and making informed changes.

**Observable signals:**
- Player changes tactics when initial approach fails (switches weapons, changes positioning)
- Player disengages from unfavorable fights rather than committing to losing engagements
- Player recognizes when they're at a disadvantage and adjusts accordingly
- Player repeats the same failed approach multiple times (low adaptability)
- Player responds appropriately to unexpected events (third parties, zone changes, new threats)
- Player learns from mistakes within the same match (applies lessons immediately)

---

## 7. Threat Awareness

**Description:** The player's ability to identify, prioritize, and respond to threats in their environment, including other players, the storm, and environmental hazards.

**Why it matters:** Threat awareness is essential for survival and decision-making. Players who are unaware of threats make poor decisions and die to preventable causes. Good threat awareness allows players to make informed choices about when to engage, when to avoid, and how to position. This dimension focuses on the player's information processing rather than mechanical skill.

**Observable signals:**
- Player notices and responds to audio cues (footsteps, gunfire, vehicles)
- Player scans environment proactively rather than only when directly threatened
- Player prioritizes threats appropriately (immediate danger vs. distant threats)
- Player fails to notice obvious threats (enemies in view, storm proximity)
- Player uses visual and audio information to track multiple threats
- Player anticipates threats based on game state (likely player locations, rotation paths)
- Player gets surprised by threats that should have been detectable

---

## 8. Moment-to-Moment Flow

**Description:** The smoothness and coherence of the player's actions, including the logical progression from one action to the next, efficient movement, and clear intent in decision-making.

**Why it matters:** Flow state is associated with engagement and learning. When gameplay feels choppy, disconnected, or inefficient, it breaks immersion and reduces the player's ability to focus on higher-level strategy. Smooth flow allows players to operate at their best and makes the game feel responsive and fair. This dimension captures the "feel" of gameplay quality.

**Observable signals:**
- Player's actions flow logically from one to the next (looting → positioning → engagement)
- Player moves efficiently without unnecessary backtracking or hesitation
- Player's actions show clear intent and purpose
- Abrupt, disconnected actions that suggest confusion or lack of planning
- Player wastes time on inefficient actions (excessive looting, poor pathing)
- Smooth transitions between different gameplay phases (looting, rotating, fighting)
- Player appears to be "fighting the controls" or making inefficient inputs

---

## Framework Usage Notes

**For Annotations:**
- Each gameplay moment can be scored on these dimensions (e.g., 1-5 scale or qualitative labels)
- Multiple dimensions may apply to a single moment
- Dimensions can be used to identify specific learning opportunities

**For Critiques:**
- Focus on dimensions where the player shows weakness or inconsistency
- Provide specific, actionable feedback tied to observable signals
- Highlight moments where dimensions interact (e.g., poor threat awareness leading to bad positioning)

**For Scoring:**
- Avoid aggregating into a single "skill score"
- Instead, track patterns across dimensions over time
- Identify which dimensions are strengths vs. areas for improvement

