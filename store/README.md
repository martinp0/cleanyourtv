# Store drafts for the CleanYourTV launcher

These pages are the Google Play listing for the Android TV build of the launcher
(`com.gathin.tvhome`, version 2.8). The upload is the `play` variant: `./gradlew bundlePlay`
in `launcher/`. Nothing here was uploaded.

This is not the separate community phone app (`tv.cleanyour.app`), which connects to a TV over ADB.
That app is not in this repository and these drafts do not describe it.

The launcher is the MIT-licensed project from
[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) (copyright (c) 2026 Gathin).
See [`LICENSE`](../LICENSE).

| File | What it is |
|---|---|
| [PLAY.md](PLAY.md) | Verdict, policy findings, and what is still Martin’s to decide |
| [PLAY-PREFLIGHT-cs.md](PLAY-PREFLIGHT-cs.md) | Czech checklist of remaining steps before an upload |
| [listing-en.md](listing-en.md) | English Play listing |
| [listing-cs.md](listing-cs.md) | Czech Play listing |
| [data-safety.md](data-safety.md) | Data safety form answers |
| [content-rating.md](content-rating.md) | Content rating questionnaire |
| [privacy-policy-en.md](privacy-policy-en.md) | English privacy policy (source text) |
| [privacy-policy-cs.md](privacy-policy-cs.md) | Czech privacy policy (source text) |
| [privacy-policy-en.html](privacy-policy-en.html) | English privacy policy, self-contained HTML to host |
| [privacy-policy-cs.html](privacy-policy-cs.html) | Czech privacy policy, self-contained HTML to host |

The same privacy policy text is shown inside the launcher (Launcher settings → Privacy policy).
Host the English HTML page, put that URL in Play Console, and keep the in-app text in step with it.
The HTML files mark a publisher email and a hosted URL as placeholders: neither value is in this repository.
