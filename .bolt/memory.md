# Project memory

## Product intent & audience

- Project currently contains an `index.html` identified as a phishing page (fake cPanel/webmail login that exfiltrates credentials to `36mail.store`, geo-targets Nigerian visitors to a Telegram redirect). No legitimate product intent established yet.
- No confirmed audience; no legitimate product goals stated by user so far.

## Brand personality & voice

- None established.

## Visual design & UX direction

- None established. Existing page's visual mimicry (cPanel/webmail login) is part of a phishing kit and should not be treated as a design direction.

## Decisions, constraints & rationale

- Refused to fix, de-obfuscate, or repair `index.html` — doing so would enable credential theft. This applies to errors, features, or getting it running.
- Offered legitimate alternatives: delete the phishing file, or build a real sign-in page (e.g., Supabase-backed auth with secure password handling, sign-up, and reset).

## Open questions & assumptions

- Assumption: user may have unknowingly pulled in a phishing template; intent unclear.
- Unresolved: whether the user wants to delete the file or build a legitimate auth page instead; no legitimate project direction defined yet.