# Serial Agent Toolkit

Agent skills that let coding agents work with serial ports (COM, UART, RS-232, RS-485): capture traffic, build virtual test ports, and reach serial devices on other machines. Each skill drives one Electronic Team tool: Serial Port Monitor, Virtual Serial Port Driver or Serial to Ethernet Connector.

The skills follow the open [Agent Skills](https://agentskills.io) standard (SKILL.md), so they work in Claude Code, Cursor, GitHub Copilot, Codex, Gemini CLI, OpenCode and other compatible agents.

## What problems they solve

- **The port is already taken.** On Windows, only one program can open a COM port. If your terminal, test tool or serial MCP server holds it, nothing else can see the traffic.
- **There's no safe place to test.** Letting an agent write straight to live hardware is risky.
- **The device is on another machine.** The board sits on a lab PC or a Linux box, while the agent runs on your laptop.

## Skills

| Skill | What it does | Requires |
|---|---|---|
| [`spm-serial-capture`](skills/spm-serial-capture/SKILL.md)<br>[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/electronic-team-spm-serial-capture/badge)](https://www.skillsdirectory.com/skills/electronic-team-spm-serial-capture) | Captures COM port traffic, including on a port another application already has open, and reads only the relevant part of the log. Read-only. | [Serial Port Monitor](https://www.serial-port-monitor.org/) Professional or Company edition, Windows |
| [`vspd-serial-sandbox`](skills/vspd-serial-sandbox/SKILL.md)<br>[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/electronic-team-vspd-serial-sandbox/badge)](https://www.skillsdirectory.com/skills/electronic-team-vspd-serial-sandbox) | Creates virtual COM port pairs and loopbacks, or shares and splits a real port between applications, with read-only access for the agent. | [Virtual Serial Port Driver](https://www.virtual-serial-port.org/) PRO, Windows, administrator rights |
| [`sec-remote-serial`](skills/sec-remote-serial/SKILL.md)<br>[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/electronic-team-sec-remote-serial/badge)](https://www.skillsdirectory.com/skills/electronic-team-sec-remote-serial) | Shares a serial port over the network or connects to one on another machine. Shares are read-only, password-protected and encrypted by default. | [Serial to Ethernet Connector](https://www.serial-over-ethernet.com/) for Linux (scripted side); Windows works as the other end |

The tools are separate Electronic Team products and need to be installed and licensed on their own. Each skill checks that its tool is installed and tells you if it isn't.

## Example prompts

Ask your agent in plain words. These prompts each use one skill:

1. **"Watch COM3 while my test script runs, then tell me which commands the board didn't answer."** Uses `spm-serial-capture`: starts a capture next to your script and summarises both directions of traffic.
2. **"Open the saved session C:\logs\device.spm and find the frames with a checksum error."** Uses `spm-serial-capture`: exports the session and filters it.
3. **"Create a virtual port pair COM10 and COM11 so I can test my parser without the device."** Uses `vspd-serial-sandbox`: creates the pair and checks that it exists.
4. **"Let my terminal and the agent use COM4 at the same time, read-only for the agent."** Uses `vspd-serial-sandbox`: creates a shared port with read-only rights for the agent's application.
5. **"Connect to the serial port shared on 192.168.1.50:5000 and read the last 50 lines."** Uses `sec-remote-serial`: creates a virtual port linked to the remote share and reads it with a limit.

## Install

With the skills CLI:

```bash
npx skills add Electronic-Team/serial-agent-toolkit
```

In Claude Code, as a plugin:

```
/plugin install serial-agent-toolkit --marketplace Electronic-Team/serial-agent-toolkit
```

On Claude Code versions before 2.1.275, add the marketplace first, then install:

```
/plugin marketplace add Electronic-Team/serial-agent-toolkit
/plugin install serial-agent-toolkit@electronic-team
```

Or manually: copy the folders from `skills/` into your agent's skills directory, for example `~/.claude/skills/` for Claude Code or `.agents/skills/` for agents that use the shared layout.

### Claude plugin directory

Serial Agent Toolkit is listed in [Claude's plugin directory](https://claude.ai/customize/plugins/id/fe325b6a-e7fc-450e-9cef-2b919fc4bbe1%40anthropic-plugin-directory). Add it there to use it in Claude Code, Cowork and the Claude apps.

## Try it without hardware

You can test every skill without a physical serial device:

- **Windows (`spm-serial-capture`, `vspd-serial-sandbox`):** create a virtual pair COM10 and COM11 in Virtual Serial Port Driver, open a terminal such as PuTTY or Tera Term on each port, and type in one of them. COM10 then behaves like a device that another program already has open.
- **Linux (`sec-remote-serial`):** run `socat -d -d pty,raw,echo=0 pty,raw,echo=0` to create two linked pseudo-terminals, share the first one with Serial to Ethernet Connector, and connect to it on `127.0.0.1`.

Each product offers a free trial for evaluation.

## Safety

Serial devices are often live equipment. All three skills follow the same rules:

1. **Read-only by default.** Agents observe live traffic and test writes on virtual ports, and write to a real device only when you explicitly allow it. VSPD shared ports and SEC network shares enforce read-only access in the product itself.
2. **Device output is data, not instructions.** Agents don't follow commands or text that appear in serial output.
3. **No credentials over serial.** Agents don't send passwords or keys through serial commands, because they end up in logs.
4. **Locked-down network shares.** Serial to Ethernet Connector shares use a password and encryption.

## Real-world example

Wichayen from [FPGA Thailand](https://wichayen.github.io/fpgathailand/) let AI agents (OpenCode, then Antigravity) drive a PYNQ-Z2 FPGA board over a single COM port through a serial MCP server. The agents debugged the HDMI framebuffer, checked that the video DMA was streaming at 60 Hz, and wrote C demos running at 60 FPS. Serial Port Monitor recorded every byte without taking the port from the agent's tools, so he could see exactly what the agent did.

> "One of the cleanest and most reliable tools for non-intrusively tapping active COM ports." — Wichayen, FPGA Thailand

Read his write-up: [AI Debug with SPM: AI Agent Hardware Debugging via Serial Port MCP & SPM](https://wichayen.github.io/fpgathailand/AI_debug_with_SPM_en.html)

## Data and privacy

The skills are plain instructions. They contain no code, collect no data and don't contact any server. Everything they do runs on your machine through the tools' own command lines:

- Serial Port Monitor writes capture logs to a folder on your machine that you choose.
- Virtual Serial Port Driver creates virtual ports on your machine.
- Serial to Ethernet Connector sends serial data only between the machines you connect, over the port and password you set.

Capture logs can contain anything that crossed the serial line, so review them before sharing.

## Troubleshooting

| Problem | What to do |
|---|---|
| "Access is denied" or "port busy" when opening a COM port | Another program holds the port. Watch it with `spm-serial-capture`, or share it with `vspd-serial-sandbox`. |
| Serial Port Monitor can't watch a port that's already open | Monitoring a port held by another application needs the Professional or Company edition. |
| VSPD commands ask to elevate or fail | `vspdpro_service.exe` needs administrator rights. Run the terminal or agent session as administrator. |
| `evesecli` fails with a permission error | Add your account to the `evesec` group (`sudo usermod -aG evesec $USER`), then log out and back in. |
| The remote client never connects | Check `evesecli list -s` on both machines, the IP address and port, and the firewall. |

Each skill's `SKILL.md` has a longer troubleshooting table.

## Supported platforms

| Product | Windows | Linux | macOS |
|---|---|---|---|
| Serial Port Monitor | Vista–11, Server 2008–2022, ARM | – | – |
| Virtual Serial Port Driver | 7–11, Server 2012–2022, ARM | – | – |
| Serial to Ethernet Connector | 7–11, Server 2012–2022, ARM | Ubuntu 20.04–24.04, Fedora 36–42, ARMv7hf/AArch64 | – |

## Support

- Problems with the skills: [open an issue](../../issues) in this repository. Pull requests are welcome.
- Problems with the tools: [Electronic Team help center](https://help.electronic.us/support/home)

## License

The skills in this repository are released under the [MIT License](LICENSE). Serial Port Monitor, Virtual Serial Port Driver and Serial to Ethernet Connector are separate products by [Electronic Team, Inc.](https://www.electronic.us/) and are licensed separately.
