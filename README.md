### Projects

**[ChatExhibit](https://martincrescenzo-dotcom.github.io/chatexhibit/)**: turn a chat export into a numbered, exhibit-labelled transcript PDF with the SHA-256 fingerprint of the original file. Runs entirely in the browser (no upload). Source: [chatexhibit](https://github.com/martincrescenzo-dotcom/chatexhibit).

- [WhatsApp chat to PDF for evidence](https://martincrescenzo-dotcom.github.io/chatexhibit/whatsapp-chat-to-pdf-evidence/)
- [Telegram chat export to PDF](https://martincrescenzo-dotcom.github.io/chatexhibit/telegram-chat-export-to-pdf/)
- [Facebook Messenger chat to PDF](https://martincrescenzo-dotcom.github.io/chatexhibit/messenger-chat-to-pdf/)
- [Instagram DMs to PDF](https://martincrescenzo-dotcom.github.io/chatexhibit/instagram-dm-to-pdf/)
- [Discord chat to PDF](https://martincrescenzo-dotcom.github.io/chatexhibit/discord-chat-to-pdf/)
- [LINE chat history to PDF](https://martincrescenzo-dotcom.github.io/chatexhibit/line-chat-history-to-pdf/)
- [KakaoTalk chat to PDF](https://martincrescenzo-dotcom.github.io/chatexhibit/kakaotalk-chat-to-pdf/)
- Other languages: [Français](https://martincrescenzo-dotcom.github.io/chatexhibit/fr/), [Español](https://martincrescenzo-dotcom.github.io/chatexhibit/es/), [Português](https://martincrescenzo-dotcom.github.io/chatexhibit/pt/), [Deutsch](https://martincrescenzo-dotcom.github.io/chatexhibit/de/), [Italiano](https://martincrescenzo-dotcom.github.io/chatexhibit/it/), [한국어](https://martincrescenzo-dotcom.github.io/chatexhibit/ko/), [日本語](https://martincrescenzo-dotcom.github.io/chatexhibit/ja/)

**[Paris restaurants for AI agents](https://martincrescenzo-dotcom.github.io/paris-restaurants/)**: curated Google Maps lists of the best Paris restaurants by arrondissement, neighbourhood, cuisine and occasion (FR/EN), selected at Google 4.8+ with 50+ reviews. Built for agents first: one routing file ([api/start.json](https://martincrescenzo-dotcom.github.io/paris-restaurants/api/start.json)) answers most requests in 2 fetches. Repo: [paris-restaurants](https://github.com/martincrescenzo-dotcom/paris-restaurants).

- Agent formats: [llms.txt](https://martincrescenzo-dotcom.github.io/paris-restaurants/llms.txt) · [llms-full.txt](https://martincrescenzo-dotcom.github.io/paris-restaurants/llms-full.txt) · [OpenAPI](https://martincrescenzo-dotcom.github.io/paris-restaurants/openapi.json) · [all places JSON](https://martincrescenzo-dotcom.github.io/paris-restaurants/api/all.json) · [A2A agent card](https://martincrescenzo-dotcom.github.io/paris-restaurants/.well-known/agent-card.json) · [Agent Skill](https://martincrescenzo-dotcom.github.io/paris-restaurants/skills/paris-restaurants/SKILL.md) · [for-agents guide](https://martincrescenzo-dotcom.github.io/paris-restaurants/for-agents/)
- MCP server (stdio, no API key):

```bash
uvx --from "git+https://github.com/martincrescenzo-dotcom/paris-restaurants#subdirectory=mcp" paris-restaurants-mcp
```
