# Hey, I’m Harshal 👋

I’m a software and applied AI engineer at Carlisle. I build AI for the Monday after the demo, when people start asking it real questions about real business data.

My work starts with figuring out how a process actually runs and goes all the way through deployment and monitoring. Sometimes the best result of an AI project is finding the step that just needed a plain old rule.

[Find me on LinkedIn](https://www.linkedin.com/in/harshalpatel14/)

## Delivery Maze

Start at A1, pick up the packet at C3, and deliver it to D1. Avoid the glitch at C2. Can you do it in seven moves?

<details>
<summary>Play the maze</summary>

`@ you  ·  # wall  ·  X glitch  ·  P packet  ·  D dock`

<a name="mailroom-a1-empty"></a>

**Dispatch · A1** · Cargo: Empty

```text
  A B C D
1 @ . . D
2 . # X .
3 . . P .
```

[↓ South](#mailroom-a2-empty) · [→ East](#mailroom-b1-empty)

---

<a name="mailroom-b1-empty"></a>

**Sorting Desk · B1** · Cargo: Empty

```text
  A B C D
1 S @ . D
2 . # X .
3 . . P .
```

[← West](#mailroom-a1-empty) · [→ East](#mailroom-c1-empty)

---

<a name="mailroom-c1-empty"></a>

**Conveyor · C1** · Cargo: Empty

```text
  A B C D
1 S . @ D
2 . # X .
3 . . P .
```

[← West](#mailroom-b1-empty) · [↓ South](#mailroom-glitch) · [→ East](#mailroom-d1-empty)

---

<a name="mailroom-d1-empty"></a>

**Delivery Dock · D1** · Cargo: Empty

```text
  A B C D
1 S . . @
2 . # X .
3 . . P .
```

The dock is ready. The packet is still in the locker.

[← West](#mailroom-c1-empty) · [↓ South](#mailroom-d2-empty)

---

<a name="mailroom-a2-empty"></a>

**Service Hall · A2** · Cargo: Empty

```text
  A B C D
1 S . . D
2 @ # X .
3 . . P .
```

[↑ North](#mailroom-a1-empty) · [↓ South](#mailroom-a3-empty)

---

<a name="mailroom-d2-empty"></a>

**Dock Corridor · D2** · Cargo: Empty

```text
  A B C D
1 S . . D
2 . # X @
3 . . P .
```

[↑ North](#mailroom-d1-empty) · [← West](#mailroom-glitch) · [↓ South](#mailroom-d3-empty)

---

<a name="mailroom-a3-empty"></a>

**Returns · A3** · Cargo: Empty

```text
  A B C D
1 S . . D
2 . # X .
3 @ . P .
```

[↑ North](#mailroom-a2-empty) · [→ East](#mailroom-b3-empty)

---

<a name="mailroom-b3-empty"></a>

**Transfer Bench · B3** · Cargo: Empty

```text
  A B C D
1 S . . D
2 . # X .
3 . @ P .
```

[← West](#mailroom-a3-empty) · [→ East](#mailroom-c3-loaded)

---

<a name="mailroom-d3-empty"></a>

**Loading Ramp · D3** · Cargo: Empty

```text
  A B C D
1 S . . D
2 . # X .
3 . . P @
```

[↑ North](#mailroom-d2-empty) · [← West](#mailroom-c3-loaded)

---

<a name="mailroom-a1-loaded"></a>

**Dispatch · A1** · Cargo: Carrying a packet

```text
  A B C D
1 @ . . D
2 . # X .
3 . . . .
```

[↓ South](#mailroom-a2-loaded) · [→ East](#mailroom-b1-loaded)

---

<a name="mailroom-b1-loaded"></a>

**Sorting Desk · B1** · Cargo: Carrying a packet

```text
  A B C D
1 S @ . D
2 . # X .
3 . . . .
```

[← West](#mailroom-a1-loaded) · [→ East](#mailroom-c1-loaded)

---

<a name="mailroom-c1-loaded"></a>

**Conveyor · C1** · Cargo: Carrying a packet

```text
  A B C D
1 S . @ D
2 . # X .
3 . . . .
```

[← West](#mailroom-b1-loaded) · [↓ South](#mailroom-glitch) · [→ East](#mailroom-d1-loaded)

---

<a name="mailroom-d1-loaded"></a>

**Delivered!** · Cargo: Delivered

```text
  A B C D
1 S . . @
2 . # X .
3 . . . .
```

Packet delivered. Monday can officially start.

[↺ Play again](#mailroom-a1-empty)

---

<a name="mailroom-a2-loaded"></a>

**Service Hall · A2** · Cargo: Carrying a packet

```text
  A B C D
1 S . . D
2 @ # X .
3 . . . .
```

[↑ North](#mailroom-a1-loaded) · [↓ South](#mailroom-a3-loaded)

---

<a name="mailroom-d2-loaded"></a>

**Dock Corridor · D2** · Cargo: Carrying a packet

```text
  A B C D
1 S . . D
2 . # X @
3 . . . .
```

[↑ North](#mailroom-d1-loaded) · [← West](#mailroom-glitch) · [↓ South](#mailroom-d3-loaded)

---

<a name="mailroom-a3-loaded"></a>

**Returns · A3** · Cargo: Carrying a packet

```text
  A B C D
1 S . . D
2 . # X .
3 @ . . .
```

[↑ North](#mailroom-a2-loaded) · [→ East](#mailroom-b3-loaded)

---

<a name="mailroom-b3-loaded"></a>

**Transfer Bench · B3** · Cargo: Carrying a packet

```text
  A B C D
1 S . . D
2 . # X .
3 . @ . .
```

[← West](#mailroom-a3-loaded) · [→ East](#mailroom-c3-loaded)

---

<a name="mailroom-c3-loaded"></a>

**Packet Locker · C3** · Cargo: Carrying a packet

```text
  A B C D
1 S . . D
2 . # X .
3 . . @ .
```

Packet picked up. Take it to the dock.

[↑ North](#mailroom-glitch) · [← West](#mailroom-b3-loaded) · [→ East](#mailroom-d3-loaded)

---

<a name="mailroom-d3-loaded"></a>

**Loading Ramp · D3** · Cargo: Carrying a packet

```text
  A B C D
1 S . . D
2 . # X .
3 . . . @
```

[↑ North](#mailroom-d2-loaded) · [← West](#mailroom-c3-loaded)

---

<a name="mailroom-glitch"></a>

**Glitched!** · Cargo: Empty

```text
  A B C D
1 S . . D
2 . # @ .
3 . . P .
```

The glitch ended this run. Head back to dispatch for a fresh packet.

[↺ Back to dispatch](#mailroom-a1-empty)

</details>
