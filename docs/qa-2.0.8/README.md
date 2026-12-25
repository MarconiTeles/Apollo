# Apollo 2.0.8 (108)

Moves the review backend off Cloudflare. `ReviewBackend.base` and, in the bundled Apollo Review, `ReviewLiveSession.base` now point to `https://review.srv2260551.hstgr.cloud`, which runs the same backend code over the same data. `reviewViewerBase` stays on `marconiteles.github.io/apollo-review`: links already written in ClickUp keep working, because that page now redirects to the new server with the query and hash intact. Nothing changes on screen.

`swift test` with the three React flags passed 274 XCTest tests (4 skipped) and 33 Swift Testing tests. The 4 skipped `ReviewBackendE2ETests` fail when enabled: they seed reviews with `/session/save`, and since 2026-07-21 the backend answers 404 to a save on a review nobody opened. A temporary test driving the real `ReviewBackend` and `ReviewLiveSession` against the new server passed: open, save, read back, conclude and confirm.

App (95450463-c788-440b-a568-062fce002cb5) and DMG (1269176e-8c03-4a5a-8a56-cf9bf3106809) notarized with the `HubbleNotary` profile, stapled and accepted by Gatekeeper. The ZIP's Ed25519 signature verifies against the unchanged public key. Bundled Ollama is the same 0.40.15 as 2.0.7. ZIP `793b9d5d2884b88bdaf48912947c0550f1aea7112e96f1afa4cb88e95b566b00` (54251022 bytes), DMG `c8783e58a73b343a634dbf7fc34af03962a43ba29209473dea09d1a662be3a2a`.
