# Bash Scripting for Blue Team

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/security-automation/bash-blue-team). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Defensive automation and Linux auditing. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Bash_Scripting_for_Blue_Team_Writeup.pdf)

## Executive summary

The report documents unsafe filename handling, validation blocks, scheduled jobs, firewall thresholds, monitoring timeouts and incomplete process lookups.

## Scope and evidence

- Evidence source: Script source and terminal screenshots.
- Original report: linked above; preserved unchanged.

## Investigation approach

Inspect input validation and control flow; compare static code with observed output; examine cron and listening ports; record errors instead of assuming scripts succeed.

## Defensive interpretation

Use least privilege, strict input validation, dry runs, audit logging and review before automatic blocking.

## Limitations and confidence

No final score, trap or ps runtime evidence, or completed exit-status output; one lesson answer remains disputed.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
