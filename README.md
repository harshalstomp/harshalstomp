# Hey, I’m Harshal 👋

I’m a software and applied AI engineer at Carlisle. I build AI for the Monday after the demo, when people start asking it real questions about real business data.

My work starts with figuring out how a process actually runs and goes all the way through deployment and monitoring. Sometimes the best result of an AI project is finding the step that just needed a plain old rule.

[Find me on LinkedIn](https://www.linkedin.com/in/harshalpatel14/)

## Ghost in the Grid

Ghost past the mailroom bot, grab the packet at B2, and get it to the dock at D1.

<details>
<summary>👻 Play Ghost in the Grid</summary>

Tap a neighboring tile to move, or tap Wait to stay put. The bot moves one tile with every turn. ⚠️ marks where it’s headed. You get caught if you land there or swap tiles with the bot.

👻 You · 🤖 Bot · ⚠️ Bot’s next tile · 📦 Packet · 📡 Dock · ⬛ Wall

<a name="ghost-a2-p1-empty"></a>

**A2 · Hands empty** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p2-empty) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | ⚠️ [→ B2](#ghost-caught) | 🤖 | ▫️ |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a2-p2-empty)** · Fast delivery: 5 turns · Replay challenge: deliver without waiting

---

<a name="ghost-a1-p2-empty"></a>

**A1 · Hands empty** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p3-empty) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p3-empty) | 🤖 | ▫️ | ▫️ |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a1-p3-empty)**

---

<a name="ghost-a2-p2-empty"></a>

**A2 · Hands empty** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p3-empty) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | 🤖 [→ B2](#ghost-b2-p3-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a2-p3-empty)**

---

<a name="ghost-b1-p3-empty"></a>

**B1 · Hands empty** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p4-empty) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | 📦 [↓ B2](#ghost-b2-p4-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-b1-p4-empty)**

---

<a name="ghost-a2-p3-empty"></a>

**A2 · Hands empty** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p4-empty) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | 📦 [→ B2](#ghost-b2-p4-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-a2-p4-empty)**

---

<a name="ghost-a1-p3-empty"></a>

**A1 · Hands empty** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p4-empty) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p4-empty) | 📦 | ▫️ | ▫️ |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-a1-p4-empty)**

---

<a name="ghost-b2-p3-loaded"></a>

**B2 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ [↑ B1](#ghost-b1-p4-loaded) | ⬛ | 📡 |
| 2 | ▫️ [← A2](#ghost-a2-p4-loaded) | 👻 | ▫️ [→ C2](#ghost-c2-p4-loaded) | ▫️ |
| 3 | ⬛ | 🤖 [↓ B3](#ghost-b3-p4-loaded) | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-b2-p4-loaded)**

Packet secured. Head for D1.

---

<a name="ghost-b2-p4-loaded"></a>

**B2 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ [↑ B1](#ghost-b1-p1-loaded) | ⬛ | 📡 |
| 2 | ▫️ [← A2](#ghost-a2-p1-loaded) | 👻 | ⚠️ [→ C2](#ghost-caught) | ▫️ |
| 3 | ⬛ | ▫️ [↓ B3](#ghost-b3-p1-loaded) | 🤖 | ▫️ |

**[⏳ Wait](#ghost-b2-p1-loaded)**

Packet secured. Head for D1.

---

<a name="ghost-a1-p4-empty"></a>

**A1 · Hands empty** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p1-empty) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p1-empty) | 📦 | ⚠️ | ▫️ |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ |

**[⏳ Wait](#ghost-a1-p1-empty)**

---

<a name="ghost-b1-p4-empty"></a>

**B1 · Hands empty** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p1-empty) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | 📦 [↓ B2](#ghost-b2-p1-loaded) | ⚠️ | ▫️ |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ |

**[⏳ Wait](#ghost-b1-p1-empty)**

---

<a name="ghost-a2-p4-empty"></a>

**A2 · Hands empty** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p1-empty) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | 📦 [→ B2](#ghost-b2-p1-loaded) | ⚠️ | ▫️ |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ |

**[⏳ Wait](#ghost-a2-p1-empty)**

---

<a name="ghost-b1-p4-loaded"></a>

**B1 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p1-loaded) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | ▫️ [↓ B2](#ghost-b2-p1-loaded) | ⚠️ | ▫️ |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ |

**[⏳ Wait](#ghost-b1-p1-loaded)**

---

<a name="ghost-c2-p4-loaded"></a>

**C2 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ▫️ [← B2](#ghost-b2-p1-loaded) | 👻 | ▫️ [→ D2](#ghost-d2-p1-loaded) |
| 3 | ⬛ | ▫️ | 🤖 [↓ C3](#ghost-caught) | ▫️ |

**[⏳ Wait](#ghost-caught)**

---

<a name="ghost-b3-p4-loaded"></a>

**B3 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ▫️ [↑ B2](#ghost-b2-p1-loaded) | ⚠️ | ▫️ |
| 3 | ⬛ | 👻 | 🤖 [→ C3](#ghost-c3-p1-loaded) | ▫️ |

**[⏳ Wait](#ghost-b3-p1-loaded)**

---

<a name="ghost-a2-p4-loaded"></a>

**A2 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p1-loaded) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | ▫️ [→ B2](#ghost-b2-p1-loaded) | ⚠️ | ▫️ |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ |

**[⏳ Wait](#ghost-a2-p1-loaded)**

---

<a name="ghost-b1-p1-loaded"></a>

**B1 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p2-loaded) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | ⚠️ [↓ B2](#ghost-caught) | 🤖 | ▫️ |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-b1-p2-loaded)**

---

<a name="ghost-b3-p1-loaded"></a>

**B3 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ⚠️ [↑ B2](#ghost-caught) | 🤖 | ▫️ |
| 3 | ⬛ | 👻 | ▫️ [→ C3](#ghost-c3-p2-loaded) | ▫️ |

**[⏳ Wait](#ghost-b3-p2-loaded)**

---

<a name="ghost-a2-p1-loaded"></a>

**A2 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p2-loaded) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | ⚠️ [→ B2](#ghost-caught) | 🤖 | ▫️ |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a2-p2-loaded)**

---

<a name="ghost-b2-p1-loaded"></a>

**B2 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ [↑ B1](#ghost-b1-p2-loaded) | ⬛ | 📡 |
| 2 | ▫️ [← A2](#ghost-a2-p2-loaded) | 👻 | 🤖 [→ C2](#ghost-caught) | ▫️ |
| 3 | ⬛ | ▫️ [↓ B3](#ghost-b3-p2-loaded) | ▫️ | ▫️ |

**[⏳ Wait](#ghost-caught)**

Packet secured. Head for D1.

---

<a name="ghost-b1-p1-empty"></a>

**B1 · Hands empty** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p2-empty) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | ⚠️ [↓ B2](#ghost-caught) | 🤖 | ▫️ |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-b1-p2-empty)**

---

<a name="ghost-a1-p1-empty"></a>

**A1 · Hands empty** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p2-empty) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p2-empty) | ⚠️ | 🤖 | ▫️ |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a1-p2-empty)**

---

<a name="ghost-a1-p1-loaded"></a>

**A1 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p2-loaded) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p2-loaded) | ⚠️ | 🤖 | ▫️ |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a1-p2-loaded)**

---

<a name="ghost-d2-p1-loaded"></a>

**D2 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 [↑ D1](#ghost-delivered) |
| 2 | ▫️ | ⚠️ | 🤖 [← C2](#ghost-c2-p2-loaded) | 👻 |
| 3 | ⬛ | ▫️ | ▫️ | ▫️ [↓ D3](#ghost-d3-p2-loaded) |

**[⏳ Wait](#ghost-d2-p2-loaded)**

---

<a name="ghost-c3-p1-loaded"></a>

**C3 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ⚠️ | 🤖 [↑ C2](#ghost-c2-p2-loaded) | ▫️ |
| 3 | ⬛ | ▫️ [← B3](#ghost-b3-p2-loaded) | 👻 | ▫️ [→ D3](#ghost-d3-p2-loaded) |

**[⏳ Wait](#ghost-c3-p2-loaded)**

---

<a name="ghost-a1-p2-loaded"></a>

**A1 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p3-loaded) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p3-loaded) | 🤖 | ▫️ | ▫️ |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a1-p3-loaded)**

---

<a name="ghost-b1-p2-loaded"></a>

**B1 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p3-loaded) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | 🤖 [↓ B2](#ghost-b2-p3-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-b1-p3-loaded)**

---

<a name="ghost-c3-p2-loaded"></a>

**C3 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | 🤖 | ▫️ [↑ C2](#ghost-c2-p3-loaded) | ▫️ |
| 3 | ⬛ | ⚠️ [← B3](#ghost-caught) | 👻 | ▫️ [→ D3](#ghost-d3-p3-loaded) |

**[⏳ Wait](#ghost-c3-p3-loaded)**

---

<a name="ghost-b3-p2-loaded"></a>

**B3 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | 🤖 [↑ B2](#ghost-caught) | ▫️ | ▫️ |
| 3 | ⬛ | 👻 | ▫️ [→ C3](#ghost-c3-p3-loaded) | ▫️ |

**[⏳ Wait](#ghost-caught)**

---

<a name="ghost-a2-p2-loaded"></a>

**A2 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p3-loaded) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | 🤖 [→ B2](#ghost-b2-p3-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-a2-p3-loaded)**

---

<a name="ghost-b1-p2-empty"></a>

**B1 · Hands empty** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p3-empty) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | 🤖 [↓ B2](#ghost-b2-p3-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ |

**[⏳ Wait](#ghost-b1-p3-empty)**

---

<a name="ghost-d3-p2-loaded"></a>

**D3 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | 🤖 | ▫️ | ▫️ [↑ D2](#ghost-d2-p3-loaded) |
| 3 | ⬛ | ⚠️ | ▫️ [← C3](#ghost-c3-p3-loaded) | 👻 |

**[⏳ Wait](#ghost-d3-p3-loaded)**

---

<a name="ghost-c2-p2-loaded"></a>

**C2 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | 🤖 [← B2](#ghost-b2-p3-loaded) | 👻 | ▫️ [→ D2](#ghost-d2-p3-loaded) |
| 3 | ⬛ | ⚠️ | ▫️ [↓ C3](#ghost-c3-p3-loaded) | ▫️ |

**[⏳ Wait](#ghost-c2-p3-loaded)**

---

<a name="ghost-d2-p2-loaded"></a>

**D2 · Packet secured** · Patrol B2 → B3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 [↑ D1](#ghost-delivered) |
| 2 | ▫️ | 🤖 | ▫️ [← C2](#ghost-c2-p3-loaded) | 👻 |
| 3 | ⬛ | ⚠️ | ▫️ | ▫️ [↓ D3](#ghost-d3-p3-loaded) |

**[⏳ Wait](#ghost-d2-p3-loaded)**

---

<a name="ghost-b1-p3-loaded"></a>

**B1 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [← A1](#ghost-a1-p4-loaded) | 👻 | ⬛ | 📡 |
| 2 | ▫️ | ▫️ [↓ B2](#ghost-b2-p4-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-b1-p4-loaded)**

---

<a name="ghost-a2-p3-loaded"></a>

**A2 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ [↑ A1](#ghost-a1-p4-loaded) | ▫️ | ⬛ | 📡 |
| 2 | 👻 | ▫️ [→ B2](#ghost-b2-p4-loaded) | ▫️ | ▫️ |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-a2-p4-loaded)**

---

<a name="ghost-a1-p3-loaded"></a>

**A1 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p4-loaded) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p4-loaded) | ▫️ | ▫️ | ▫️ |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ |

**[⏳ Wait](#ghost-a1-p4-loaded)**

---

<a name="ghost-c2-p3-loaded"></a>

**C2 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ▫️ [← B2](#ghost-b2-p4-loaded) | 👻 | ▫️ [→ D2](#ghost-d2-p4-loaded) |
| 3 | ⬛ | 🤖 | ⚠️ [↓ C3](#ghost-caught) | ▫️ |

**[⏳ Wait](#ghost-c2-p4-loaded)**

---

<a name="ghost-d3-p3-loaded"></a>

**D3 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ▫️ | ▫️ | ▫️ [↑ D2](#ghost-d2-p4-loaded) |
| 3 | ⬛ | 🤖 | ⚠️ [← C3](#ghost-caught) | 👻 |

**[⏳ Wait](#ghost-d3-p4-loaded)**

---

<a name="ghost-c3-p3-loaded"></a>

**C3 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ▫️ | ▫️ [↑ C2](#ghost-c2-p4-loaded) | ▫️ |
| 3 | ⬛ | 🤖 [← B3](#ghost-caught) | 👻 | ▫️ [→ D3](#ghost-d3-p4-loaded) |

**[⏳ Wait](#ghost-caught)**

---

<a name="ghost-d2-p3-loaded"></a>

**D2 · Packet secured** · Patrol B3 → C3

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 [↑ D1](#ghost-delivered) |
| 2 | ▫️ | ▫️ | ▫️ [← C2](#ghost-c2-p4-loaded) | 👻 |
| 3 | ⬛ | 🤖 | ⚠️ | ▫️ [↓ D3](#ghost-d3-p4-loaded) |

**[⏳ Wait](#ghost-d2-p4-loaded)**

---

<a name="ghost-a1-p4-loaded"></a>

**A1 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 👻 | ▫️ [→ B1](#ghost-b1-p1-loaded) | ⬛ | 📡 |
| 2 | ▫️ [↓ A2](#ghost-a2-p1-loaded) | ▫️ | ⚠️ | ▫️ |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ |

**[⏳ Wait](#ghost-a1-p1-loaded)**

---

<a name="ghost-d2-p4-loaded"></a>

**D2 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 [↑ D1](#ghost-delivered) |
| 2 | ▫️ | ▫️ | ⚠️ [← C2](#ghost-caught) | 👻 |
| 3 | ⬛ | ▫️ | 🤖 | ▫️ [↓ D3](#ghost-d3-p1-loaded) |

**[⏳ Wait](#ghost-d2-p1-loaded)**

---

<a name="ghost-d3-p4-loaded"></a>

**D3 · Packet secured** · Patrol C3 → C2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ▫️ | ⚠️ | ▫️ [↑ D2](#ghost-d2-p1-loaded) |
| 3 | ⬛ | ▫️ | 🤖 [← C3](#ghost-c3-p1-loaded) | 👻 |

**[⏳ Wait](#ghost-d3-p1-loaded)**

---

<a name="ghost-d3-p1-loaded"></a>

**D3 · Packet secured** · Patrol C2 → B2

| | A | B | C | D |
| :---: | :---: | :---: | :---: | :---: |
| 1 | ▫️ | ▫️ | ⬛ | 📡 |
| 2 | ▫️ | ⚠️ | 🤖 | ▫️ [↑ D2](#ghost-d2-p2-loaded) |
| 3 | ⬛ | ▫️ | ▫️ [← C3](#ghost-c3-p2-loaded) | 👻 |

**[⏳ Wait](#ghost-d3-p2-loaded)**

---

<a name="ghost-caught"></a>

**👀 Spotted.** The bot caught you with one very suspicious parcel route.

[↺ Play again](#ghost-a2-p1-empty)

---

<a name="ghost-delivered"></a>

**📦 Delivered!** The bot would like the record to show it was just doing its job.

Try the run again without using Wait.

[↺ Play again](#ghost-a2-p1-empty)

</details>

