# CTF case notes

[Portfolio](https://github.com/Hashreena) · [Projects](../Cybersecurity-Projects/README.md)

These short reviews draw on team competition notes. They focus on how to evaluate evidence and leave out flags, credentials and private discussions.

## HackNYX · After Hours

[View the disk analysis excerpt (PDF)](HackNYX/After-Hours.pdf)

**Question**  
How much confidence should an analyst place in a string recovered from a disk image?

**Evidence**  
The initial search returned several strings that resembled answers. The team notes also identified a filesystem and records from the authentication log, shell history and application files.

**Assessment**  
A string alone gives little context. A filesystem record connects text to a file, and the rotation entries in the authentication log provide a way to check the order of events. A report should distinguish a candidate finding from a corroborated one.

## NEXSEC · n8n

[View the memory analysis excerpt (PDF)](NEXSEC/n8n.pdf)

**Question**  
What can repeated login requests and a listening port tell us about an incident?

**Evidence**  
The notes describe repeated attempts against one account and a socket associated with a running process in the memory capture.

**Assessment**  
Several passwords tried against one account suggest repeated password guessing. Confirming a successful login would require a separate success event or session record. A port number can suggest a service, but the exact version needs independent evidence such as package metadata.
