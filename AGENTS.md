# Duck Duck Debug

Hackathon app: voice rubber duck debugger for Java codebases.

- `Frontend/`: React + webpack (port 3000).
- `Backend/`: Express + MongoDB (`server.js`, port 8000).
- `Backend/rag_services/`: Flask + LangChain (`app.py`, port 5001). Run from that directory; paths are relative.
- `DummyProj/`: sample Java files to upload.

## Facts

- The frontend hardcodes `localhost:8000` and `localhost:5001`.
- `Backend/models/bert4.pth` is gitignored and required by the Flask service.
- Require paths `schemas/user` and `schemas/code` differ in case from the filenames, so Linux fails to start.
- The repos `Duck_Duck_Debug_Frontend` and `Duck_Duck_Debug_Backend` hold separate, diverged copies.

To prove a change works, follow `.claude/skills/verify/SKILL.md`.

Product: `docs/PRODUCT.md`. Design: `docs/DESIGN.md`.
