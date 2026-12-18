# ATSEP Level B – Communications Engineering Learning Guide

This is an expanded, beginner-first interactive study aid built around the user's confirmed 29-activity course structure.

## What's included

- The existing course-topic lessons for COM VCE 101–109, COM DAT 112–118, COM TRP 119–120 and COM REC 121.
- COM VCE 110 – Communication Chain.
- DPR PRC 410 – Operating Systems (supplementary beginner Linux/OS teaching pending the official module deck).
- COM_DAT LAB – Networks and DPR_PRC 410 LAB – Operating Systems Laboratory (illustrative, isolated training exercises; not approved operational procedures).
- Course activity guidance for 001, 030, COM Voice 071/072 and COM Data 071/072.
- Nine supporting foundations/reference sections: electrical fundamentals, signals/frequency/wavelength, decibels/RF power, networking foundations, Linux command line, fault-finding method, safety/operational engineering, test equipment and glossary.
- Visual diagrams, knowledge checks and applied fault-finding scenarios. Scenario solutions are revealed interactively.

## Important course boundary

The supplied 52-page `ATSEP Qualification COM – Final Test Study Guide.pdf` covers VCE 101–109, DAT 112–118, TRP 119–120, REC 121 and a Functional Safety topic numbered 122. The user's confirmed full course list includes VCE 110 and DPR PRC 410, which are not detailed in that PDF. Therefore, 110 and 410 and the laboratory content are clearly presented as additional teaching material until the official controlled decks/workbooks are provided. The source guide's 122 Functional Safety material is retained as supplementary material; it is not counted among the user's 29 course activities.

The network lab and operating-systems lab are safe training templates for an isolated VM/lab only. They are not instructions to test, scan, capture, change or restart operational ATC systems. Always follow current controlled course material, instructor direction, local safety rules, authorisations, equipment manuals and operational procedures.

Knowledge-check questions in this guide are authored study questions, not official examination questions.

## Use on GitHub Pages

1. Extract the ZIP.
2. Create or open a GitHub repository.
3. Upload `index.html` and `README.md` to the repository root.
4. In repository Settings → Pages, choose deployment from the `main` branch and `/ (root)`.
5. Save and wait for GitHub Pages to publish the site.

The guide is a self-contained HTML page and its diagrams are embedded. No build step is required.

## New interactive engineering exercises

- **RF link-budget calculator (F03):** estimates free-space path loss and received power from editable transmitter, antenna, feeder and path-loss values. It is an educational estimate, not a coverage guarantee.
- **Packet journey (F04):** step through application, transport, network, data-link, physical and forwarding concepts.
- **Linux fault investigation (F05):** a staged simulated outage using `systemctl`, `journalctl`, `df`, `ps` and `ss`; it demonstrates why ping alone does not establish application health.

These exercises use illustrative values and simulated evidence. They are not approved operational procedures.


## Engineering calculations workshop

The guide now includes an interactive ATSEP engineering calculations workshop covering Ohm’s law and power, dBm/dBW conversion, decibel power ratios, frequency/wavelength, PCM bit rates and ideal network transfer time. Calculations are educational examples; they are not equipment acceptance limits or maintenance procedures.


## Practical networking workshop (F11)

- Beginner-first coverage of IPv4 addressing and CIDR subnetting, network/broadcast/host ranges, switches and routers, VLANs and trunks, MAC addresses and ARP, DNS and DHCP, TCP/UDP and ports, routing, and basic Wireshark interpretation.
- Interactive subnet calculator for IPv4 addresses and /1 to /30 prefixes.
- Staged simulated fault-finding exercise for a workstation that cannot reach an application, using scope, IP configuration, gateway, DNS and service-level reasoning.
- Includes a networking diagram, ATC-flavoured examples, nine knowledge-check questions and practical safety boundaries.

All addresses and evidence are fictional. Use packet capture and diagnostic tools only in an isolated training lab or with explicit authorisation; this guide is not an operational network procedure. The guide now contains 41 learning sections (including supplementary workshops and foundations; not 41 official course modules).

## Navigation update
The learning guide now uses a course-portal navigation layout with collapsible groups for the official COM course areas and supplementary engineering workshops. It includes full-content search (including lesson text and objectives), expand/collapse controls, a dashboard with progress, a continue-learning shortcut, visited-module indicators, and a mobile slide-out course menu. Progress and the last-opened module are stored locally in the browser when local storage is available.
