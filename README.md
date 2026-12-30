# I like open source

It's a file scanner that checks entire open sources projects folders for malware, leaked secrets and suspicious dependencies. No need to go through thousands of files manually.

It detects:
- **Malware:** Built-in signatures, YARA rules, suspicious PE/ELF/Mach-O headers and PowerShell obfuscation.
- **Archive threats:** Zip bombs and path traversal attempts.
- **Secrets:** Passwords, API keys, tokens, private PEM keys and credit card numbers (Luhn validation).
- **Dependency issues:** Unpinned versions, Git dependencies and URLs containing embedded credentials in package.json, requirements.txt, Cargo and Go files.

Each finding comes with a risk level and confidence score, with MITRE ATT&CK mapping and an overall project score out of 100.

You also get terminal, JSON, HTML and SARIF reports.

Runs on Windows and Linux, written in C++20, completely offline. No telemetry, no network requests and no files sent anywhere.

Pretty useful tool if you work with large codebases.

I like open source.
