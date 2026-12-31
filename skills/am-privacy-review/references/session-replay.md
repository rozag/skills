# Session replay

- **Leaks:** input values, page text, LogRocket network bodies; `identify` with name and email. A replay of an account page shows every field on it to everyone with dashboard access.
- **Control:** LogRocket `dom.inputSanitizer`, `dom.textSanitizer`, `network.requestSanitizer`, `responseSanitizer`, `data-private`; FullStory `fs-exclude`, `fs-mask` (private-by-default is a dashboard setting); Hotjar `data-hj-suppress`; Clarity `data-clarity-mask`.
- **Grep:** `LogRocket\.\(init\|identify\)\|inputSanitizer\|requestSanitizer\|data-private\|FS(\|FS\.identify\|fs-exclude\|fs-mask\|hotjar\|data-hj-suppress\|clarity\|data-clarity-mask`
