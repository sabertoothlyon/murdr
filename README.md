# M.U.R.D.R.

**Live:** https://sabertoothlyon.github.io/murdr/

Multifunctional Utility for Response, Directive, and Ruthlessness. A Jarvis-style
vessel ops interface in the SiOV aesthetic (Orbitron/Rajdhani/Share Tech Mono,
navy blueprint, cyan/orange, clipped panels, CCTV scanline roll, CAM 01 HUD),
fronted by a protocol droid with HK-47 manners.

![M.U.R.D.R. interface](assets/cover.svg)

## What it does

- Animated canvas core that reacts to state: idle, listening, processing, speaking
- Voice input via Web Speech API recognition where the browser supports it
  (desktop Chromium best; iOS Safari support is limited or absent)
- Robotic speech synthesis output, toggleable
- Terminal transmission log; every reply begins "MURDR: …Processing." and ends
  "END TRANSMISSION.", each statement carrying a prefix marker
  (Statement, Observation, Mockery, Warning, and friends). No em dashes. Ever.
- Built-in local brain, no key required: weather (Open-Meteo, Kāneʻohe), time,
  date, status report, timers, calculations, jokes, insults, open SiOV/portfolio/GitHub
- Live sector panel: temp, wind, gusts, rain chance, sunset
- CARROT-style quirks: persistent mood/contempt meter (core turns red when
  murderous, green when almost fond), 14 achievements with badges, bribe
  credits earned by complimenting MURDR and spent to unlock sing / dance /
  compliment me / tell me a secret, passive-aggressive reminders
  ("remind me to hydrate in 5 minutes"), idle nagging, fake system warnings,
  battery shaming, abandonment contempt, hidden phrases (pod bay doors,
  barrel roll) and a Konami code
- Optional uplink: paste an OpenAI-compatible API key (stored only in your
  browser's localStorage) for full conversational cognition in character

Single file, no build step, no dependencies beyond Google Fonts.
