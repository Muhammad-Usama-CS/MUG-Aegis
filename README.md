# MUG Aegis 4.1

**Windows endpoint triage and digital forensics**  
Muhammad Usama Â· MUG TECH Â· CHFI

MUG Aegis brings file scanning, evidence collection and incident reporting into one Windows desktop application. Investigate a suspicious file, review detection rules, compare SHA-256 hashes and document findings in a case.

## Getting started

1. Extract the full portable release ZIP from GitHub Releases into a writable folder on Windows x64 with .NET Framework 4.8.
2. Verify the file in PowerShell from the download folder.

~~~powershell
Get-FileHash -LiteralPath '.\MUG Aegis.exe' -Algorithm SHA256
~~~

Expected SHA-256

~~~text
AB61C451886DA314FF7B44E72E453DF8B67630A6C5EB4EC70106F95D0939ACA9
~~~

3. Launch the application. Start with Incident Response to create a case or Antivirus to check engine availability. Ctrl+K searches tools. Alt+Left returns from an embedded tool.

This is an unsigned portable application. Verify the download before running it. Keep Windows security controls enabled. Keep Support beside the EXE. YARA and ClamAV are included for offline scanning. Update the included database snapshot before relying on results.

## Included scanners

- [Classic YARA](https://github.com/VirusTotal/yara) scanner and compiler. See Support/YARA/COPYING.txt.
- 1564 YARA rule files from [Elastic](https://github.com/elastic/protections-artifacts), [Yara-Rules](https://github.com/Yara-Rules/rules) and local starters. See each collection's license under Support/YARA/Rules. Validate before scanning. Some rules require external inputs. Test with Support/Examples/yara-demo-target.txt.
- [ClamAV 1.5.4](https://github.com/Cisco-Talos/clamav/releases/tag/clamav-1.5.4) command-line scanner and FreshClam with main, daily and bytecode databases. Open Antivirus and choose ClamAV. See Support/Scanners/ClamAV/COPYING.txt and COPYING for licenses. The scanner runs as a separate executable. The unmodified source archive is in Support/ThirdParty/clamav-1.5.4.tar.gz.

## Optional integrations

Microsoft Defender uses the existing Windows installation. VirusTotal requires a separate API key and transmits a hash for remote lookup. Tron by vocatus requires a separate verified package.

## Investigation workflow

1. Open Incident Response and create or select a case.
2. Record scope and preserve original evidence. Collect process, network and startup information on an authorized system.
3. Review artifacts in Digital Forensics and correlate detections in Threat Hunting.
4. Document findings and export a report. Review any remediation separately on a working copy.

Rule matches need analyst review. Skipped files and invalid rules reduce coverage. This application does not guarantee a clean system or provide continuous endpoint protection. Quarantine, repairs and Tron can modify system state.

## Privacy and reporting

Keep evidence, logs, keys and quarantine contents outside Git. Use synthetic samples for bug reports. Do not publish sensitive vulnerability details in public issues.

## Rights

Copyright Muhammad Usama, MUG TECH. The application source code is private. Third-party products remain subject to their own licenses.

