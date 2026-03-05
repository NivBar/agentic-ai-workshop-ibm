# Operation Blockbuster — NEXUS Agentic Bootcamp

An interactive HTML presentation for the IBM watsonx Orchestrate Agent Development Kit (ADK) bootcamp. This presentation guides participants through building AI agents using a cinematic spy-thriller narrative.

## 🎬 Overview

**Operation Blockbuster** is a hands-on workshop where participants become mission commanders tasked with stopping a villain from disrupting a major cinema event. Through this engaging storyline, participants learn to build three types of AI agents:

- **RAG Agent** (Retrieval-Augmented Generation) - Queries movie review data from AstraDB
- **Search Agent** - Performs live web searches for events and news
- **Command Agent** - Orchestrates multiple agents in watsonx Orchestrate

## 🚀 Quick Start

### View the Presentation

1. **Clone this repository:**
   ```bash
   git clone <your-repo-url>
   cd <repo-name>
   ```

2. **Open the presentation:**
   - Simply open `bootcamp-presentation-v2.html` in any modern web browser
   - Or use a local server: `python -m http.server 8000`

### GitHub Pages Deployment

To host this presentation online:

1. Go to your repository **Settings** → **Pages**
2. Select your branch (usually `main`) as the source
3. Click **Save**
4. Access your presentation at: `https://[username].github.io/[repo-name]/bootcamp-presentation-v2.html`

## 📁 Repository Structure

```
.
├── bootcamp-presentation-v2.html    # Main presentation file
├── images/                          # All presentation assets
│   ├── background.png              # Presentation background
│   ├── bob_logo.png                # IBM BOB logo
│   ├── nano_banana.png             # Gemini Nano Banana logo
│   ├── 01_title_situation_room.png # Story slides
│   ├── 02_situation_command_center.png
│   ├── 03_villain_maestro.png
│   ├── 04_threat_countdown_cinema.png
│   ├── 05a_rosh.png                # Agent portraits
│   ├── 05b_arkhion.png
│   ├── 05c_siman.png
│   ├── 06_architecture.png         # Architecture diagram
│   ├── 08b_langflow.mp4            # Demo videos
│   ├── 08c_wxo.mp4
│   ├── 09b_astra_collection.mp4
│   ├── 09c_astra_overview.mp4
│   ├── 13a_wxo_agent_creation.mp4
│   ├── 13c_mcp_wxo_add_server.mp4
│   ├── 13d_mcp_langflow_share.mp4
│   ├── 13e_mcp_command_generator.mp4
│   ├── 16_final_mission_chat.mp4
│   └── ... (additional screenshots and images)
└── README.md                        # This file
```

## 🎯 Presentation Features

### Navigation
- **Sidebar Menu**: Click any section to jump directly to that slide
- **Keyboard Shortcuts**:
  - `→` or `Space`: Next slide
  - `←`: Previous slide
  - `F`: Toggle fullscreen
- **Navigation Buttons**: Previous/Next buttons at the bottom of each slide

### Interactive Elements
- **Expandable Sections**: Click on sections with ▼ to reveal detailed content
- **Copy Buttons**: Click 📋 to copy prompts and commands to clipboard
- **Video Demos**: Embedded videos demonstrate key workflows
- **Fullscreen Mode**: Immersive presentation experience

### Slide Structure

1. **Story** (Slides 1-6)
   - Title & Mission Brief
   - Situation Room
   - The Villain
   - The Threat
   - Your Team (3 AI Agents)
   - Architecture Overview

2. **Build** (Slides 7-15)
   - What You'll Build
   - Prerequisites Setup
   - Act 1: RAG Agent (AstraDB + Langflow)
   - Act 2: Search Agent (Langflow)
   - Act 3: Command Prompts
   - Act 3: Command Agent (watsonx Orchestrate)
   - Connect MCP + Knowledge Base

3. **Mission** (Slides 16-19)
   - Final Mission Demo
   - Mission Complete
   - Questions

## 🛠️ Technical Details

### Technologies Used
- **Pure HTML/CSS/JavaScript** - No external dependencies
- **Responsive Design** - Works on desktop and tablet devices
- **Modern Browser Features** - Clipboard API, Video playback, Flexbox layout

### Browser Compatibility
- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ⚠️ Requires modern browser with ES6+ support

### File Size
- HTML: ~1,800 lines (self-contained with embedded styles and scripts)
- Images: ~27 files (PNG images and MP4 videos)
- Total: Approximately 50-100MB (due to video content)

## 📝 Customization

The presentation is designed to be easily customizable:

1. **Content**: Edit the HTML file to modify slide content
2. **Styling**: All CSS is embedded in the `<style>` section
3. **Images**: Replace files in the `images/` folder (maintain same filenames)
4. **Navigation**: Modify the sidebar menu structure in the HTML

## 🎓 Workshop Information

### Prerequisites
Participants need:
- AstraDB account (free tier available)
- Langflow access
- watsonx Orchestrate access
- API keys for Watsonx and SerpAPI

### Duration
Approximately 2-3 hours for the full workshop

### Learning Outcomes
- Build RAG agents with vector databases
- Create web search agents
- Orchestrate multiple agents
- Integrate MCP (Model Context Protocol) servers
- Deploy agents in production environments

## 📄 License

Created by: Niv Bardas  
Presentation code: IBM BOB 🤖  
Images: Gemini Nano Banana 🍌

## 🤝 Contributing

This presentation is part of the IBM watsonx Orchestrate ADK bootcamp materials. For questions or improvements, please contact the workshop organizers.

## 📞 Support

For technical issues or questions about the workshop content, please refer to the IBM watsonx Orchestrate ADK documentation or contact your workshop instructor.

---

**Ready to save the cinema? Open the presentation and begin Operation Blockbuster!** 🎬🕵️
