# 에이아이 (AI) - AI Phone Agent

This is a startup app. Quality and security must be perfect at all times.
Every decision—architecture, code, UX, data handling—must meet production-grade standards.
Never cut corners. Never ship insecure code. Never compromise on user privacy.

## Project Identity
- App Name (Korean): 에이아이
- App Name (English): AI
- App Store Title: 에이아이 - 내 폰안에 AI 만능비서, 무엇이든 도와드립니다.
- Platform: Android (primary), iOS (future)

## Architecture Principles
- ALL sensitive data (recordings, messages, contacts) stored ONLY on device, encrypted
- Server handles ONLY: STT/TTS processing, LLM API calls (via Dashboard proxy)
- This privacy-first design is a core brand differentiator — emphasize in all marketing
- Backend integrated with existing Dashboard project (~/Project/Dashboard) on AWS
- Quota/billing managed by Dashboard's virtualized usage-based system (weighted tokens across multiple models)

## Target Audience
- Primary: Adults 40s-60s+ (older generation)
- STT/TTS performance is CRITICAL — these users rely on voice interaction
- UX must be simple: large fonts, clear icons, voice-first interface
- Use best-in-class STT/TTS per language (not one-size-fits-all)

## Working Principles
- For anything that can be done on the web, use the Playwright MCP plugin to do it directly. When login is required, ask the user to log in first.
- Do not guess or assume — verify by actually browsing the page.

## Market Rollout
- Phase 1: Korea only (Korean language)
- Phase 2: USA (English)
- Phase 3: Europe (French, German, Spanish)
- Phase 4: Japan (Japanese)
