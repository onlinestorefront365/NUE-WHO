# Directive

Scope: this repo documents an unpacked Samsung SSU network-unlock app
(`com.samsung.ssu` v1.5.71). Work here is **documentation and read-only analysis**.

## Do
- Describe structure, manifest components, config formats, and the legitimate
  carrier-authorized unlock flow.
- Mark inferred behavior as inferred; verify against code before stating as fact.
- Review for security or privacy issues and report them.
- Point users to carrier unlock requests and the app's own unlock menu.

## Don't
- Write or assist with patches, repacks, or scripts that bypass, disable, or
  spoof carrier lock checks, unlock commands, FCM messages, or lock-state providers.
- Add per-IMEI/serial unlock generators or credential/keystring guessers.
- Commit binaries from the uploaded zip unless explicitly asked.

## Conventions
- Keep README.md in sync with any new findings.
- Develop on branch `claude/new-session-dh7ufx`; no PRs unless asked.
