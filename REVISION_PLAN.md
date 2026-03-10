# Presentation Revision Plan
## Operation Blockbuster - NEXUS Agentic Bootcamp

---

## Executive Summary

This plan outlines targeted improvements to enhance clarity, reduce cognitive load, and improve flow for non-technical participants while maintaining the existing narrative structure and pacing. The focus is on surgical edits that keep text concise and visuals professional.

---

## Overall Strategy

### Core Principles
1. **Early Context**: Introduce tool-story connections earlier to reduce confusion
2. **Visual Hierarchy**: Differentiate instructions from explanations through formatting
3. **Concise Content**: Keep text minimal while maintaining clarity
4. **Consistent Terminology**: Standardize language throughout (code vs. pattern)
5. **Guided Workflow**: Add step-by-step numbering in Acts for clarity
6. **Professional Aesthetics**: Maintain attractive visuals that enhance understanding

### Terminology Decision
**Standardize on "code"** throughout the presentation:
- Rationale: "Code" is simpler, more direct, and fits the spy/thriller narrative better
- Replace all instances of "pattern" with "code" except where "pattern" refers to the patterns file in Knowledge
- Update: "code-like patterns" → "codes" or "code values"


---

## Slide-by-Slide Changes

### Slide 4: THE THREAT (Critical Early Improvement)
**Current Issue**: Audience doesn't understand why multiple agents/tools are needed until much later

**Changes**:
1. **Add concise solution hints to the riddle box**:

```
Revised riddle text:
"The code lies in the archive we seized → Database search needed
The when and where lie in what is happening now → Live web search needed
Two sources. Two tools."
```

2. **Add compact visual callout** below the riddle box:
```html
<div class="mission-brief" style="margin-top: 15px; font-size: 0.95em; border-left: 4px solid #8b7dd8; padding: 12px;">
    <p><strong>The Solution:</strong></p>
    <p>📚 Archive → RAG tool | 🌐 Live events → Search tool | 🎯 Orchestrator coordinates both</p>
</div>
```

**Impact**: Participants understand the "why" early, without adding excessive text.

---

### Slide 6: ARCHITECTURE
**Current Issue**: Architecture diagram appears before participants understand what they're building

**Solution** (Using Option 1 as requested): Add concise explanatory text above the diagram

```html
<div class="slide-content">
    <div class="mission-brief" style="margin-bottom: 20px; font-size: 1.05em;">
        <p><strong>This diagram shows the system you will build:</strong></p>
        <p style="font-size: 0.95em; margin-top: 8px;">
            One orchestrator coordinates two specialized agents—database search (RAG) and live web search—to deliver a unified briefing.
        </p>
    </div>
    <div class="image-placeholder image-placeholder-large slide-image-viewport">
        <!-- existing diagram -->
    </div>
</div>
```

**Impact**: Clear context without excessive text, maintains visual focus on diagram.

---

### Slide 7: WHAT YOU'LL BUILD
**Current Issue**: No changes needed, but ensure terminology consistency

**Changes**:
1. Update terminology in Act 3 description:
```
Current: "Description + Behavior prompts, connect AstraDB in knowledge"
Revised: "Description + Behavior prompts, connect AstraDB in Knowledge, connect both Langflow flows via MCP"
```

---

### Slide 9: ACT 1 - RAG (Part A: Database Setup)
**Current Issue**: Large text blocks, unclear step progression

**Changes** (Keep as separate slide, streamline content):

```html
<ul class="step-list">
    <li class="step-item">
        <span class="step-number">1</span>
        <strong>GO TO ASTRADB</strong> → astra.datastax.com → Sign up or log in
    </li>
    <li class="step-item">
        <span class="step-number">2</span>
        <strong>CREATE DATABASE</strong> → Use existing or create new
    </li>
    <li class="step-item">
        <span class="step-number">3</span>
        <strong>CREATE COLLECTION</strong> → Name: <code>movie_reviews</code>
        <div class="step-detail">
            <!-- video -->
            <div class="code-block">Collection name: movie_reviews</div>
        </div>
    </li>
    <li class="step-item">
        <span class="step-number">4</span>
        <strong>VERIFY DATA</strong>
        <div class="step-detail">
            <p style="font-size: 0.9em;">Data auto-created or pre-loaded. Will connect to WxO later.</p>
            <!-- video -->
        </div>
    </li>
</ul>
```

---

### Slide 10: ACT 1 - RAG (Part B: Build Langflow Agent)
**Current Issue**: Dense instructions, unclear visual hierarchy

**Changes** (Streamlined with clear prompts):

```html
<ul class="step-list">
    <li class="step-item">
        <span class="step-number">1</span>
        <strong>CREATE FLOW</strong> → Langflow: New Flow → Name: RAG or ARCHIVE
    </li>
    <li class="step-item">
        <span class="step-number">2</span>
        <strong>ADD COMPONENTS</strong> → Chat Input, AstraDB, Parse Data, Prompt, Agent, Chat Output
    </li>
    <li class="step-item">
        <span class="step-number">3</span>
        <strong>CONFIGURE ASTRADB</strong>
        <div class="step-detail">
            <div class="code-block">Collection: movie_reviews | Search: Similarity | Top K: 100</div>
        </div>
    </li>
    <li class="step-item">
        <span class="step-number">4</span>
        <strong>SET PROMPT TEMPLATE</strong>
        <div class="step-detail">
            <div class="code-block" style="font-size: 0.9em;">You are a database search agent.

Context from database: {context}
User question: {question}

Task: Search the context for values that look like codes (UUIDs, numeric IDs, dates in YYYYMMDD format, or hexadecimal strings).

Output format: Return one value only. No labels, no explanations. Just the value.

If multiple values found: Return the first UUID, or first numeric ID, or first date found.
If no values found: Return "01c92869be0d415f892869be0d415fd8"</div>
        </div>
    </li>
    <li class="step-item">
        <span class="step-number">5</span>
        <strong>CONNECT COMPONENTS</strong>
        <div class="step-detail">
            <div class="code-block">Chat Input → AstraDB (search)
Chat Input → Prompt (question)
AstraDB → Parse Data → Prompt (context)
Prompt → Agent → Chat Output</div>
        </div>
    </li>
    <li class="step-item">
        <span class="step-number">6</span>
        <strong>TEST FLOW</strong>
        <div class="step-detail">
            <div class="code-block" style="background: #1a4d1a; border-color: #4a9d4a;">Test query: "What code-like values are in the database?"</div>
        </div>
    </li>
</ul>
```

**Prompt Clarity**: The RAG prompt now clearly describes:
- What the agent is (database search agent)
- What data it receives (context and question)
- What task to perform (search for specific value types)
- How to format output (one value, no labels)
- Fallback behavior (what to return if nothing found)

---


---

### Slide 11: ACT 2 - SEARCH
**Current Issue**: Dense text, needs streamlining and clearer prompts

**Changes** (Streamlined with detailed prompt):

```html
<ul class="step-list">
    <li class="step-item">
        <span class="step-number">1</span>
        <strong>CREATE FLOW</strong> → Langflow: New Flow → Name: SEARCH or SIGNAL
    </li>
    <li class="step-item">
        <span class="step-number">2</span>
        <strong>ADD COMPONENTS</strong> → Chat Input, Unified Web Search (as tool), Agent, Chat Output
    </li>
    <li class="step-item">
        <span class="step-number">3</span>
        <strong>CONNECT COMPONENTS</strong>
        <div class="step-detail">
            <p style="font-size: 0.9em;">Chat Input → Agent | Web Search → Agent (tools) | Agent → Chat Output</p>
        </div>
    </li>
    <li class="step-item">
        <span class="step-number">4</span>
        <strong>SET AGENT INSTRUCTIONS</strong>
        <div class="step-detail">
            <div class="code-block" style="font-size: 0.95em;">You are a web search agent. Use the web search tool to find information about large public events.

Task: When asked about events in Israel, search for large public events (film premieres, concerts, conferences, sports events, festivals).

Geographic filter: Only return events that take place inside Israel. Do not return events in other countries, even if they mention Israel in the name.

Time filter: Only return events that are today or in the future. Ignore past events.

Output format: Return only ONE event - the soonest upcoming event (closest to today).

If no events found: Say "No upcoming large events in Israel found."

Response format: "From live web: [event name], [date], [location]"</div>
        </div>
    </li>
    <li class="step-item">
        <span class="step-number">5</span>
        <strong>TEST FLOW</strong>
        <div class="step-detail">
            <div class="code-block" style="background: #1a4d1a; border-color: #4a9d4a;">Test query: "When is the next large event in Israel?"</div>
        </div>
    </li>
</ul>
```

**Prompt Clarity**: The SEARCH prompt now clearly describes:
- What the agent is (web search agent)
- What task to perform (find large public events)
- Geographic constraints (Israel only, with specific exclusion rule)
- Time constraints (today or future only)
- Output requirements (one event, soonest)
- Fallback behavior (what to say if nothing found)
- Response format (how to structure the answer)

---

### Slide 12: ACT 3 - COMMAND PROMPTS
**Current Issue**: Dense text blocks, story jargon in prompts

**Changes** (Clear, detailed, agnostic prompts):

1. **Description** (clear purpose):
```html
<p class="section-label" style="margin-bottom: 12px; color: #8b7dd8; font-size: 1.1em;">
    <strong>Description</strong> (Agent purpose and context):
</p>
<div class="code-block" style="font-size: 1em;">You are an orchestrator agent that coordinates two specialized tools:

1. A database search tool (RAG) that queries the movie_reviews collection
2. A web search tool that finds current events in Israel

Your job: When asked, use both tools to gather information and combine their results into one clear response.</div>
```

2. **Behavior** (detailed instructions):
```html
<p class="section-label" style="margin: 18px 0 8px; color: #8b7dd8; font-size: 1.1em;">
    <strong>Behavior</strong> (How to use tools and format responses):
</p>
<div class="code-block" style="font-size: 0.95em; line-height: 1.8;">
<strong>RAG Tool Usage:</strong>
• Queries the movie_reviews database for code-like values
• When asking RAG: Request "UUIDs, numeric IDs, dates in YYYYMMDD format, or hexadecimal strings"
• Do not filter RAG results - return what RAG provides
• Optional: Reference the patterns file in Knowledge for examples of code formats

<strong>SEARCH Tool Usage:</strong>
• Finds large public events in Israel (film, concerts, conferences, sports, festivals)
• Geographic requirement: Events must be located in Israel
• Time requirement: Events must be today or in the future
• Return only ONE event: the soonest upcoming event
• If no events found: State "No upcoming large events in Israel found"

<strong>Response Format:</strong>
• When using RAG: Label as "From database: [value]"
• When using SEARCH: Label as "From live web: [event details]"
• Keep responses concise and direct
• When asked for both: Use both tools and combine results</div>
```

3. **Test prompt** (clear and agnostic):
```html
<p class="section-label" style="margin: 24px 0 8px; color: #8b7dd8; font-size: 1.1em;">
    <strong>Test Prompt</strong> (Use in chat to verify both tools work):
</p>
<div class="code-block" style="font-size: 1em;">What code values are in the database, and when is the next large event in Israel?</div>
```

**Prompt Clarity**: The COMMAND prompts now clearly describe:
- Agent's role and purpose (orchestrator of two tools)
- Detailed instructions for each tool (what to ask, what to expect)
- Geographic and time constraints for search
- Output format requirements (labeling, structure)
- Test query that exercises both tools
- No story jargon - purely technical instructions

---

### Slide 14: CONNECT MCP AND KNOWLEDGE
**Current Issue**: MCP section lacks context, too much text

**Changes** (Concise with context):

1. **Add brief MCP explanation**:
```html
<div class="mission-brief" style="font-size: 1em; margin-bottom: 20px; padding: 12px;">
    <p><strong>MCP (Model Context Protocol):</strong> Exposes Langflow flows as tools the orchestrator can call.</p>
</div>
```

2. **Streamlined steps**:
```html
<ul class="step-list">
    <li class="step-item">
        <span class="step-number">1</span>
        <strong>ADD MCP SERVER</strong> → WxO: Toolset → Add tool → MCP Server → Local server
        <!-- video -->
    </li>
    <li class="step-item">
        <span class="step-number">2</span>
        <strong>GET TOKEN</strong> → Langflow: Share → MCP server → Copy JSON
        <!-- video -->
    </li>
    <li class="step-item">
        <span class="step-number">3</span>
        <strong>GENERATE COMMAND</strong> → ibm.biz/mcp-command-generator → Paste JSON → Remove "Bearer" → Add token
        <!-- video -->
    </li>
    <li class="step-item">
        <span class="step-number">4</span>
        <strong>CONNECT</strong> → Paste command in WxO → Save → Verify both flows appear as tools
    </li>
</ul>
```

3. **Knowledge section** (keep concise):
```html
<div class="mission-brief" style="margin-top: 20px; font-size: 1em;">
    <p><strong>Add patterns file to Knowledge:</strong></p>
</div>
<ul class="step-list">
    <li class="step-item">
        <span class="step-number">5</span>
        <strong>UPLOAD FILE</strong> → Save movie_review_patterns.html → WxO: Agent → Knowledge → Add source → File
    </li>
</ul>
```

---

### Slides 17 & 18: MISSION COMPLETE / PRODUCER ARRESTED (Consolidation Opportunity)
**Current Issue**: Two similar victory slides

**Recommendation**: Combine into single "MISSION COMPLETE" slide

**Combined slide structure**:
```html
<div class="slide-title-row">
    <img src="images/05a_rosh.png" alt="Rosh" class="agent-title-portrait">
    <img src="images/05b_arkhion.png" alt="Arkhion" class="agent-title-portrait">
    <img src="images/05c_siman.png" alt="Siman" class="agent-title-portrait">
    <h1 class="slide-title">🎖️ MISSION COMPLETE</h1>
</div>
<p class="slide-subtitle">Operation Blockbuster: Success</p>

<div class="mission-brief">
    <h2>What We Built</h2>
    <div class="accomplishment-list">
        <div class="accomplishment-item">RAG in Langflow + AstraDB</div>
        <div class="accomplishment-item">SEARCH in Langflow + Web Search</div>
        <div class="accomplishment-item">COMMAND in WxO + MCP tools</div>
        <div class="accomplishment-item">Tested orchestrator with all tools</div>
    </div>
</div>

<div class="image-placeholder">
    <img src="images/17a_maestro_arrested_agents.png" alt="Mission complete">
</div>

<div class="mission-brief" style="text-align: center;">
    <p style="font-size: 1.2em; color: #8b7dd8;">
        <strong>Zero code written. Mission accomplished.</strong>
    </p>
</div>
```

**Impact**: Reduces slide count, maintains all key information, keeps visual impact.

---

## Visual Design Changes

### 1. Instruction vs. Explanation Differentiation

**Enhanced CSS for visual hierarchy** (maintains professional aesthetics):

```css
.step-number {
    background: linear-gradient(135deg, #5b4d9e 0%, #7a6bb8 100%);
    padding: 4px 12px;
    border-radius: 6px;
    font-weight: 600;
    margin-right: 10px;
    font-size: 0.85em;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.step-item strong {
    font-size: 1.05em;
    color: #8b7dd8;
    font-weight: 600;
}

.step-detail {
    font-size: 0.9em;
    color: #b8b8d4;
    margin-left: 35px;
    margin-top: 6px;
    line-height: 1.6;
}
```

---

### 2. Maintain Professional Aesthetics

**Keep attractive visual elements that enhance understanding:**

1. **Team cards** (Slide 5): Keep all styling - they're visually appealing and functional
2. **Gradient backgrounds**: Maintain for depth and visual interest
3. **Border styling**: Keep professional borders that frame content well
4. **Color scheme**: Maintain the purple/blue theme throughout
5. **Agent portraits**: Keep in title rows - they add personality and visual interest
6. **Video containers**: Keep styling - they frame content professionally

**Only remove:**
- Redundant decorative elements that don't serve content
- Excessive shadows that create visual clutter
- Borders that don't frame or separate content meaningfully

---

### 3. Spacing Improvements (Without Removing Visuals)

**Subtle spacing adjustments**:

```css
.step-item {
    margin-bottom: 18px;
    padding-bottom: 12px;
    border-bottom: 1px solid rgba(91, 77, 158, 0.15);
}

.code-block {
    padding: 18px;
    margin: 18px 0;
    line-height: 1.7;
}

.mission-brief {
    padding: 20px;
    margin: 18px 0;
}
```

**Impact**: Improves readability without sacrificing visual appeal.

---

## Content Clarity Changes

### 1. Terminology Standardization

**Global find-and-replace operations:**

| Current | Replace With | Context |
|---------|-------------|---------|
| "pattern" (when referring to secret) | "code" or "code value" | Throughout all slides |
| "code-like pattern" | "code value" | Technical descriptions |
| "patterns file" | Keep as is | Actual filename |
| "defusal code" in prompts | "code values" | Remove story jargon from prompts |

**Specific updates needed:**
- Slide 4: Riddle box text
- Slide 10: RAG prompt template (make agnostic)
- Slide 12: Description and Behavior prompts (remove story language)
- Slide 14: Knowledge section description

---

### 2. Early Context Improvements

**Summary of changes that provide early context:**

1. **Slide 4**: Added tool hints in riddle box (RAG for archive, Search for events)
2. **Slide 4**: Added visual callout explaining why multiple tools are needed
3. **Slide 6**: Added explanatory text above architecture diagram
4. **Slide 14**: Added MCP purpose explanation

These changes ensure participants understand the "why" before diving into the "how."

---

## Implementation Priority

### Phase 1: Critical Improvements (High Impact)
1. ✅ Slide 4 - Add concise solution hints
2. ✅ Slide 6 - Add architecture explanation (Option 1)
3. ✅ Slide 14 - Add brief MCP context
4. ✅ Global - Standardize terminology, remove story jargon from prompts

### Phase 2: Content Streamlining (Medium Impact)
5. ✅ Slides 9-11 - Add numbered steps, reduce text significantly
6. ✅ Slide 12 - Simplify prompts, remove story language
7. ✅ Consider consolidating Slides 9+10 and 17+18

### Phase 3: Visual Polish (Lower Impact)
8. ✅ Enhance step number styling (maintain professional look)
9. ✅ Subtle spacing improvements
10. ✅ Keep attractive visuals that enhance understanding

---

## Testing Checklist

After implementing changes, verify:

- [ ] Terminology is consistent (code vs. pattern)
- [ ] Prompts use agnostic language (no story jargon)
- [ ] Early slides (4, 6) provide context without excessive text
- [ ] Act slides have numbered steps and minimal text
- [ ] Instructions are visually distinct but professional
- [ ] MCP section explains purpose concisely
- [ ] Attractive visuals are maintained
- [ ] No slide feels text-heavy
- [ ] Overall flow is guided and progressive
- [ ] Non-technical participants can follow easily
- [ ] Slide count reduced if consolidation applied

---

## Success Metrics

The revision will be successful if:

1. **Reduced Confusion**: Participants understand tool relationships by Slide 6
2. **Improved Flow**: Acts feel like guided sequences with minimal text
3. **Better Readability**: No slide feels text-heavy or overwhelming
4. **Clear Instructions**: Participants know exactly what to do at each step
5. **Maintained Narrative**: Story and pacing remain intact
6. **Professional Appearance**: Visuals remain attractive and enhance understanding
7. **Agnostic Prompts**: Technical instructions free of story jargon

---

## Notes for Implementation

### What NOT to Change
- Story narrative and character names (in story slides)
- Existing images and videos
- Core technical content
- Professional visual styling (gradients, borders, colors)
- Team card designs

### What TO Change
- Text density (significantly reduce)
- Prompts (remove story jargon, make agnostic)
- Terminology consistency
- Early context (concise additions)
- Step numbering and progression
- Consider consolidating slides 9+10 and 17+18

### Key Constraints
- **No excessive text**: Every addition must be justified and concise
- **Maintain aesthetics**: Keep professional, attractive visuals
- **Agnostic prompts**: Technical instructions only, no story language
- **Slide consolidation**: Reduce total count where logical

### Estimated Impact
- **Time to implement**: 30-45 minutes (editing single HTML file)
- **Risk level**: Low (text and formatting changes only)
- **Disruption**: Minimal (maintains structure and visuals)
- **Improvement**: High (addresses all feedback comprehensively)

---

## Conclusion

This revision plan provides surgical improvements focused on:

1. **Early clarity** through concise solution hints
2. **Minimal text** through aggressive streamlining
3. **Agnostic prompts** removing all story jargon
4. **Professional aesthetics** maintaining attractive visuals
5. **Guided workflow** through numbered steps
6. **Slide consolidation** reducing total count where logical

All changes maintain the existing storyline and pacing while significantly improving clarity and reducing cognitive load, especially for non-technical attendees. The presentation will remain visually professional and engaging while being more accessible and easier to follow.