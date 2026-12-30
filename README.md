# Prana: Breathwork Meditation

Breathwork and pranayama for calm, focus, sleep, and energy, inside Claude.

Prana brings its public breathwork catalog and guided-session protocol into Claude. Ask about a technique, compare a few, get a conservative recommendation for how you want to feel, or follow a short guided session right in the conversation. When you want to keep practicing, open the matching session in the Prana app.

## What you can ask

- "Start a one-minute Box Breathing session"
- "I'm stressed before a meeting. Choose a one-minute breathing practice to help me calm down"
- "I want to wind down for sleep. What breathing practice should I try?"
- "Compare Box Breathing and Equal Breathing"
- "How do I do a physiological sigh?"
- "I have ten minutes and I'm new to this. What should I practice?"
- "Who should avoid Kapalabhati?"
- In a voice conversation: "Long day. Talk me through the calming breath for two minutes"

By voice, Claude leads the practice itself: it opens with what you told it, teaches the breath, counts with you, leaves you silence to breathe in sessions of about two minutes or more, and asks how it felt. The words are new each time. The timing and cautions are always Prana's.

## Shortcut commands

In Claude Code, set up a session with one command. Where Claude can show Prana's timer, it starts when you press start.

| Command | What it does |
| --- | --- |
| `/prana:breathe` | Sets up a one-minute Box Breathing session |
| `/prana:breathe 4-7-8` | Sets up the technique you name, for 1 minute. Common names work: `box`, `4-7-8`, `ujjayi`, `humming bee` |
| `/prana:breathe 4-7-8 5` | The technique you name, for the number of minutes you give (1 to 15) |
| `/prana:calm` | Picks a gentle practice for stress and sets it up |
| `/prana:focus` | Picks a practice for focus and sets it up |
| `/prana:sleep` | Picks a wind-down practice for sleep and sets it up |

Add a number of minutes to `calm`, `focus`, or `sleep`, for example `/prana:sleep 3`. For intermediate and advanced techniques, Claude shares the cautions and asks you to confirm before starting.

## What's included

- **Prana MCP server**, a remote Streamable HTTP server at `https://pranabreathworks.com/api/mcp`. It needs no sign-in.
- **Prana Breathwork Guide skill**, which helps Claude pick the right tool for each request and keep guidance brief.
- **Four shortcut commands** for Claude Code, listed above.

The server provides eight read-only tools. None of them saves anything or changes an account:

| Tool | What it does |
| --- | --- |
| `list_breathing_techniques` | Lists the published Prana techniques |
| `get_breathing_technique` | Explains one technique: steps, timing, intensity, cautions, origin, and sources. Claude compares techniques by looking up each one |
| `recommend_breathing_session` | Suggests a conservative session from your stated preferences, with cautions and up to two alternatives |
| `prepare_guided_breathwork_session` | Prepares a short guided session with an in-chat timer where supported. The timer shows the technique's own animated drawing where Prana has one, and starts only when you press start |
| `lead_breathing_by_voice` | Gives Claude the guide for leading a practice aloud in a voice conversation |
| `rest_in_silence` | Keeps time during the silences of a spoken practice |
| `prepare_breathwork_routine` | Combines up to three techniques into one practice of 3 to 15 minutes |
| `get_prana_session_link` | Returns a link to open the session in the Prana app, or the technique's page on the Prana website when the app can't open it |

## Breathing techniques

Prana includes 23 techniques. You can ask for any of them by name, and guided sessions run from 1 to 15 minutes in whole minutes. Each technique has a page with steps, cautions, and sources at https://pranabreathworks.com/techniques.

### Beginner

| Technique | Also known as | Good for | Breath holds |
| --- | --- | --- | --- |
| Full Yogic Breathing | Dirgha | Relaxing, stress relief, balance, sleep | No |
| Equal Breathing | Sama Vritti | Stress relief, focus, balance | No |
| Alternate Nostril Breathing | Nadi Shodhana | Balance, focus, stress relief | No |
| Ocean Breath | Ujjayi | Focus, stress relief, relaxing | No |
| Humming Bee Breath | Bhramari | Stress relief, sleep, relaxing | No |
| Cooling Breath | Shitali | Cooling, relaxing, stress relief | No |
| Hissing Breath | Sitkari | Cooling, relaxing, stress relief | No |
| Calming Breath | 4-6 breathing | Relaxing, stress relief, balance | No |
| Box Breathing | Square breathing | Stress relief, focus, balance | Yes |
| Sleep Reset | 4-7-8 breathing | Sleep, relaxing, stress relief | Yes |
| Physiological Sigh | Cyclic sighing | Stress relief, relaxing | No |
| Resonance Breathing | Coherent breathing | Balance, focus, stress relief | No |
| Belly Breathing | Diaphragmatic breathing | Relaxing, stress relief, balance | No |
| Pursed-Lip Breathing | — | Relaxing, stress relief | No |

### Intermediate and advanced

These need more practice, and each has its own cautions, such as pregnancy, heart conditions, high blood pressure, or anxiety. Claude shares them when you ask about a technique or start a session.

| Technique | Also known as | Level | Good for | Breath holds |
| --- | --- | --- | --- | --- |
| Left Nostril Breathing | Chandra Bhedana | Intermediate | Relaxing, cooling | No |
| One-Nostril Exhale | Anuloma | Intermediate | Relaxing, focus | No |
| One-Nostril Inhale | Pratiloma | Intermediate | Focus, balance | No |
| Interrupted Breathing | Viloma | Intermediate | Focus, balance | Yes |
| Skull-Shining Breath | Kapalabhati | Intermediate | Energizing, cleansing | No |
| Bellows Breath | Bhastrika | Advanced | Energizing, cleansing | No |
| Right Nostril Breathing | Surya Bhedana | Advanced | Energizing, focus | No |
| Breath Retention | Kumbhaka | Advanced | Focus, balance | Yes |
| Agnisar Kriya | — | Advanced | Energizing | Yes |

Agnisar is explained with its cautions only. Prana doesn't time it or recommend it; learn it in person with an experienced teacher.

## Privacy and safety

- No account or sign-in needed. The plugin works without a Prana account, and you don't need the Prana app to use it in Claude.
- Anonymous and read-only. The plugin doesn't access your Prana account, practice history, mood, biometrics, subscriptions, or health data, and it doesn't write anything.
- General wellness only. Prana doesn't diagnose, treat, or prescribe. Stop any practice if you feel dizzy, short of breath, or uncomfortable, and talk to a clinician about medical conditions.
- Sessions are short and start only when you ask for them.

Privacy policy: https://pranabreathworks.com/privacy
Terms: https://pranabreathworks.com/terms

## Support

- Website: https://pranabreathworks.com/ai
- Support: https://pranabreathworks.com/support
- Email: prana@pranabreathworks.com
