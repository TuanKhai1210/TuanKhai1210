# SOC investigation · Triage a cleared Windows audit log

Two workstations report a cleared Security log during the same shift. One has a scheduled rebuild. As the analyst taking over the queue, decide what the evidence supports for each host and what the next analyst should verify.

## Learning path

| Step | Study | Apply it to the case |
| --- | --- | --- |
| 1. Read the event | Identify the channel, provider, event ID, machine, UTC time, and subject account in [Microsoft’s 1102 event example](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-1102). | Make an evidence table with one row per event. Keep the machine that recorded the event separate from the account named in it. |
| 2. Trace the alert | Follow how [Wazuh’s EventChannel reader](https://github.com/TuanKhai1210/wazuh/blob/7804f32ab4f61f51e23330bb20734bed6e2416fe/src/engine/tools/engine-suite/src/engine_test/event_splitters/eventchannel.py) separates an XML export into individual events. Then inspect the modern Windows selection in [SigmaHQ’s log-clear rule](https://github.com/TuanKhai1210/sigma/blob/98781da19cf60c48ce6e7f2d3ad11c9ba389191a/rules/windows/builtin/security/win_security_audit_log_cleared.yml). | Write the filter in plain English or in your query language. Show which rows match and which field excludes the control row. |
| 3. Make the handoff | Read the investigation, communication, and lessons-learned sections of [the Incident-Playbook template](https://github.com/TuanKhai1210/Incident-Playbook/blob/70f9c4cf6dc20c9861f3bb69617bb49fc61f83cf/Playbook-Template.md). | Compare each matching event with the change record. Record a disposition, a reason, and the evidence you would request next. |

## Capstone brief

**Input.** These records are fictional. Times use UTC. The event references below serve as stable citations for your case note.

| Ref | Time | Host | Channel | Provider | Event ID | Subject account |
| --- | --- | --- | --- | --- | ---: | --- |
| E1 | 08:12 | LAB-WS02 | Security | Microsoft-Windows-Eventlog | 1102 | LAB\\imaging |
| E2 | 08:18 | LAB-WS07 | Security | Microsoft-Windows-Security-Auditing | 4624 | LAB\\operator |
| E3 | 08:47 | LAB-WS07 | Security | Microsoft-Windows-Eventlog | 1102 | LAB\\operator |

Change record **CHG-24** authorizes a rebuild of **LAB-WS02** by **LAB\\imaging** from **08:00 to 08:30 UTC** on the day of all three events. The case packet contains no other change records or host-owner statements.

**Deliverable.** Write a one-page shift handoff. Include the filter, an ordered timeline, and one decision per affected host. Cite the event and change-record IDs behind each decision. End with the next evidence request, who should receive it, and what answer would change the disposition.

**Completion check.** A second analyst can reproduce the two matches, account for the sign-in event, identify exactly which host and time the change covers, and distinguish evidence of a cleared log from evidence of intent.
