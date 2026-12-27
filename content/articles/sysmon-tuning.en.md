---
title: "Sysmon lab: validating and tuning a configuration by replaying known actions"
slug: "sysmon-tuning-validating-config"
date: 2026-10-12
weight: 6
summary: "Replaying known actions on a Windows server to check which Sysmon events reach Wazuh, then tuning the configuration: a missing DNS rule added, noise cut from 11 events to 0 in 30 seconds."
tags: ["Sysmon", "Wazuh", "Detection", "Tuning"]
stack: ["Sysmon", "Wazuh", "Windows Server", "PowerShell"]
---

## Context

A Sysmon lab on a Windows Server 2022 machine in the homelab, running Sysmon 15.22 (schema 4.91) with Wazuh collection already enabled. The goal: generate real events, check they reach the SIEM, then tune the configuration to keep the useful signal.

## Approach

- **Back up first**: the original configuration is copied, with an identical hash, before any change. One command restores it.
- **One action, one expected event**: each exercise (process, network connection, file, registry key, `Zone.Identifier` stream, `Run` key) is tied to the Sysmon event ID it should produce.
- **Documented tuning** in a second configuration: missing rules added, one narrow exclusion, one event type disabled.

| Action | Observed event | |---|---| | `cmd /c whoami`, `powershell Get-Date` | EID 1: image, command line, parent, user | | HTTPS connection from PowerShell | EID 3; EID 22 absent with the starting configuration | | File creation | EID 11 | | Registry key created then modified | EID 12 and 13 | | `Zone.Identifier` stream | EID 15 | | `Run` key added then removed (T1547.001) | EID 13 then EID 12 `DeleteValue` |

## What the test revealed

- DNS queries were **not logged** with the starting configuration, since it had no `DnsQuery` rule. They appear (4 events) once the rule is added.
- EID 5 (process terminated) produced **11 events in 30 seconds** with no value for the exercise: disabled, it produces 0.
- An automated administration chain generated noise on EID 1: excluded with a deliberately narrow condition on the parent process, so nothing else gets hidden.
- Events do reach Wazuh, for example rules 92203 (level 6, executable created by PowerShell) and 92212 (level 14).

## Limitation observed

The Sysmon event simulator (version 0.2, official release) was **blocked and quarantined by Defender** before producing its events. A network test run generated no EID 3: the port and process fell outside the configuration filter. This is not a detection result, only the observation that the filter was stricter than the scenario.

## Not done

The attacker-machine part, the Word macro test and the exercise on another distribution were not done in this session, because the machine or software was not available. Final cleanup was left undone on purpose so screenshots could be taken.

## Takeaway

A Sysmon configuration is validated by replaying known actions and counting events, not by reading it. Each setting here (rule added, exclusion, event disabled) is backed by a measured observation.
