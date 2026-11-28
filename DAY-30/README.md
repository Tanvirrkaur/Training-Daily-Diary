# Day 30 — Alert Analysis, Evaluation and Final Documentation

## Daily objective
Analyse Snort alerts, evaluate the lab demonstration and prepare the final training record.

## Background and concepts
An IDS alert is a signal that observed traffic matched a configured rule. It is not automatically proof of a successful attack. Alert analysis requires context: timestamp, source and destination, protocol, ports, rule message, SID and the test activity that occurred at that time.

Evaluation should consider sensor visibility, rule matching, alert usefulness, false positives, missed detections and repeatability. Numerical detection rates should only be calculated when a clearly defined set of tests and outcomes exists.

## Activities and topics covered
- Reviewed the alerts generated during controlled tests.
- Matched each alert with its corresponding test activity.
- Checked timestamps, addresses, protocol details, messages and SIDs.
- Identified any false positives or missed detections.
- Reviewed whether the sensor received all relevant packets.
- Completed the test-results table using observed evidence.
- Organised screenshots, rules, configuration notes and daily logs.
- Prepared a final summary of skills and project limitations.

## Commands and practical reference
Suggested results table:

| Test | Sensor saw packets? | Alert generated? | Interpretation |
|---|---|---|---|
| ICMP activity | `<actual result>` | `<actual result>` | `<actual observation>` |
| TCP connection | `<actual result>` | `<actual result>` | `<actual observation>` |
| Controlled scan | `<actual result>` | `<actual result>` | `<actual observation>` |

Final checks:
- Remove credentials and private information from evidence.
- Ensure screenshots are genuine.
- Confirm commands and rule syntax match the installed Snort version.
- State limitations clearly.

## Observations and learning outcome
The 30-day learning path progresses from virtualization and Linux fundamentals to network discovery and defensive monitoring with Snort. The final evaluation should be based on actual packet visibility and alert evidence.

## Daily summary
Final-day template: replace all placeholders with real observations before describing the project as completed. Summarise what worked, what did not and what could be improved.

