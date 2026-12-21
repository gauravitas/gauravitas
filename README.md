## Hi, I'm Gaurav 👋

I build AI agents that do real work for small teams: making ads, generating product images, and running the busywork around them.

Before this I spent about 10 years in product and technical product management, including **Microsoft** and **Smartlead.ai**. I still think like a PM: start with the job to be done, ship something small that works, measure it, then automate more.

### What I'm building

| Project | What it does |
| --- | --- |
| [**ai-content-engine**](https://github.com/gauravitas/ai-content-engine) | A brief, brand rules, real footage and reference videos in; finished reels, video ads and static ads out. Claude orchestrates, GPT Astra 6.3 drafts and judges blind, code checks every render, and a human approves each key step. |
| [**ai-image-studio**](https://github.com/gauravitas/ai-image-studio) | A written brief in; camera-real product and lifestyle photos out, checked against the brand rules and the real product. Running for [Woodified](https://getwoodified.com), a store selling handmade wooden products. |

The code for both lives in private repos because it holds client work. These pages explain how each system works and what it has produced.

### See it working

- 🎥 **Video walkthrough (Loom):** https://www.loom.com/share/7ed2e123b46e4b84bb1681738e59e8d1
- 🛒 **Live store using ai-image-studio output:** https://getwoodified.com

### Tools I use

- **AI:** Claude Code · Claude Opus and Sonnet · GPT Astra 6.3 · OpenAI image models · fal.ai
- **Build:** Python · TypeScript · Remotion · FFmpeg · OpenCV · Node.js
- **Creative and research:** Epidemic Sound · [Tryklint](https://tryklint.ai/) · Meta Ad Library
- **Data and commerce:** PostHog · Shopify · Instagram Graph API · Meta Ads
- **Automation:** n8n · Make

### How I work

- **Human in the loop.** Agents draft, check and suggest. A person approves anything that goes out; the AI doesn't post or spend on its own.
- **Safe by design.** Secrets stay out of code, and the agents hold read-only keys.
- **Measured, not guessed.** Timing, loudness, colour and contrast are checked in code, and results are compared against the brand's own baseline.
