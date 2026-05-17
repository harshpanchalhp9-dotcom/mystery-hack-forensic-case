Windows 8.1 Cyber Forensics Investigation

Overview



This academic group project was conducted as part of a Cybersecurity Forensics course. The investigation focused on analyzing a compromised Windows 8.1 system and reconstructing the attack timeline using digital forensic techniques.



Investigation Objectives

Verify forensic image integrity

Analyze Windows security logs

Identify suspicious user activity

Investigate privilege escalation

Reconstruct attacker behavior

Correlate forensic evidence

Key Findings

A suspicious admin account named master was created and enabled.

Magnify.exe was replaced with cmd.exe to create an accessibility backdoor.

Multiple suspicious files and taunting messages were discovered.

Security Event IDs (4720, 4722, 4728, 4624) confirmed unauthorized account creation and login activity.

Prefetch analysis revealed execution of administrative tools and accessibility binaries.

Tools \& Technologies Used

FTK Imager

Windows Event Viewer

7-Zip

Certutil

Windows Security Logs

Prefetch Analysis

Digital Forensics Techniques

Skills Demonstrated

Digital Forensics

Incident Response

Log Analysis

Windows Security Investigation

Timeline Reconstruction

Evidence Correlation

Cybersecurity Investigation

Investigation Process

Forensic image verification

File system analysis

Security log analysis

Binary integrity examination

Prefetch timeline analysis

Attack reconstruction

Conclusion



The investigation concluded that the attacker abused built-in Windows accessibility features by replacing Magnify.exe with cmd.exe, created an unauthorized administrator account, and manually interacted with the compromised system.

