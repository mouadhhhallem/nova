# Responsive UI QA checklist

Use this manual checklist after making UI or layout changes. Run the app with `npm run dev:full` as described in the contributor guide, and check each viewport at 100% browser zoom:

| Viewport | Size |
| --- | --- |
| Narrow mobile | 375 × 812 |
| Tablet | 768 × 1024 |
| Desktop | 1440 × 900 |

Use synthetic, harmless test content only. Do not upload personal files, real malware, phishing kits, or victim data. For file scans, a small text file containing `NOVA layout QA sample` is sufficient. Do not claim browser or device coverage that you have not tested.

Repeat each check at all three viewport sizes:

- [ ] **Scanner navigation:** Open the URL, File, and Message scanners from the header. Pass if every link is visible, keyboard reachable, and opens the expected scanner without horizontal page overflow.
- [ ] **Link scan:** Enter `https://example.com` on the URL scanner and submit it. Pass if the input, scan button, any status or warning, and result remain visible and usable without clipped text or horizontal overflow.
- [ ] **Message scan:** Submit a synthetic message such as `Your account is locked; visit https://example.com now.` Pass if the input, submit control, any status or warning, and result remain visible and usable without clipped text or horizontal overflow.
- [ ] **File scan:** Upload the harmless text file described above. Pass if the upload control, filename, any status or warning, and result remain visible and usable without clipped text or horizontal overflow.
- [ ] **Result details:** Inspect a completed result for each scan type. Pass if the verdict, findings, analysis details, and “Scan another” control are readable, reachable, and do not create horizontal overflow.
- [ ] **Controls and text:** Navigate each scanner with the keyboard and inspect its labels, buttons, warnings, and result text. Pass if focus is visible, controls are not clipped, and text remains legible at the selected viewport.

Record pass/fail and notes for the viewport sizes you actually checked:

| Viewport | Pass/fail | Notes |
| --- | --- | --- |
| Narrow mobile (375 × 812) | | |
| Tablet (768 × 1024) | | |
| Desktop (1440 × 900) | | |
