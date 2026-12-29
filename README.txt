ATLAS BETA 0.2
==============
A more interactive, local-first iPhone assistant prototype.

FEATURES
- Command center and chat interface
- Local task manager (add, complete, delete)
- Notes vault
- User-controlled local memory
- Basic arithmetic
- Date/time
- Opens Google searches
- Drafts message text into Notes for review
- Voice input where browser speech recognition is supported
- Spoken responses where browser speech synthesis is supported
- PWA manifest and service worker for HTTPS hosting

IMPORTANT LIMITS
This is not a connected large language model. Its command engine uses local rules and scripted responses.
It cannot take full control of iOS, read messages, access other apps' private data, change system settings,
or send messages. iOS intentionally restricts those capabilities. Data is stored in this browser's local
storage and does not sync across devices. Do not store passwords or sensitive information.

INSTALL
1. Host the contents of this folder on an HTTPS static host (for example GitHub Pages).
2. Open the published URL in Safari on iPhone.
3. Tap Share -> Add to Home Screen -> Add.
4. Open ATLAS from the Home Screen.

For real AI responses, a secure server or supported AI provider connection is needed. Never put a private
API key in the browser app. A free local model can be connected later when your PC is available, subject
to its hardware capabilities.
