# Medical and technical QA report — resumable checkpoint

## Release status

**This is not V1.0.** The checkpoint contains 385 questions and a 460-row traceability matrix, but the requested whole-bank clinical audit, row-by-row concept completeness review, and real browser tests are still outstanding. No complete-coverage claim is made.

## Scientific work completed and evidence

- The original 139 question positions remain in place. Eight additional questions were appended as PH-378–PH-385; previous IDs remain stable.
- The 21 legacy source excerpts that failed normalized linear-text matching were visually checked against the cited original PDF page images. Together with 118 normalized text/page matches, this accounts for all 139 legacy excerpts. The visually reviewed pages included printed pp. 3638, 3640, 3643, 3645, 3647, 3659, 3664, and 3670.
- All 246 questions after the original 139 have non-empty source quotations. Normalized literal matching against the supplied PDF and the printed pages/ranges found 246/246. The check verifies text presence and locator, not answer accuracy or sufficiency of the question.
- Compared with V0.11, 29 legacy printed-page locator strings were corrected and 19 questions (PH-095–PH-113) were rewritten with endpoint-specific stems, exact COR/LOE, searchable source text, and per-option explanations. No legacy answer index changed; question order, positional IDs, and the index used for stored progress remain stable. PH-062–PH-064 and PH-114 also gained specific source text and recommendation grades.
- Targeted source-table checks corrected grades in PH-140, PH-142, PH-151, PH-188, PH-194, PH-245, PH-260, and PH-310. In particular, the source tables show I A for HIV antiretroviral treatment and CTD treatment of the underlying disease; I B for achieving/maintaining low risk; and III B for the teratogenic PAH drugs during pregnancy. Recommendation grades for selected sequential combinations on printed p. 3670 were checked against the rendered table.
- Eight questions were added for source concepts identified as thin or absent in the linked bank: shunt closure at PVR 3–5 WU; the integrated diagnostic work-up and cautious PAH-drug use for PVOD/PCH; PDE5 inhibitor recommendations for severe versus non-severe PH-ILD; management-directed RHC in group 3 PH; individualized treatment of severe group 3 PH; and the GRIPHON trial-ERA footnote. Their eight quotations were included in the 246/246 verification above.
- The CSV contains 75 source inventory rows plus 385 question trace rows. Every row carries an explicit coverage/audit state. A link to a question is not counted as evidence of complete coverage. Most source inventory and question rows remain explicitly pending full independent review; the matrix is not yet proof that every concept is covered.
- The focused audit in this continuation is not a comprehensive audit of every answer, distractor, explanation, dose, cutoff, COR, or LOE across all 385 questions. Existing and newly appended material still requires that full pass.

## Technical checks completed

- JavaScript syntax checks passed for questions.js and the application’s inline script.
- Data parsing returned 385 question records: 376 SBA and 9 multiple-select.
- DOM-shim smoke test passed for initial study rendering, SBA and multi-select answer evaluation, coverage tracker opening, and bookmark persistence.
- A separate runtime harness passed for loading saved progress and light/dark preference, retaining positional progress, bookmark persistence, two-item exam scoring/review state, last-exam persistence, backup export, and backup restore.
- A mocked service-worker test passed for install precache and offline navigation fallback. This is a code-path simulation, not a real browser offline test.
- The service-worker cache and questions.js query were advanced to v1001 to prevent this updated bank being hidden by the prior checkpoint cache.
- The startup fault from an undeclared question append was removed in an earlier checkpoint; the app now loads the complete question bank directly.
- ZIP integrity and responsive/browser end-to-end tests still need to be run on a working browser runtime.

## Browser testing blocker

Real browser testing could not be performed in this workspace:

1. The system Chromium launcher at /usr/bin/chromium points to /usr/lib/chromium/chromium, which is absent.
2. Playwright’s expected browser at /home/agent/.cache/ms-playwright/chromium-1234/chrome-linux64/chrome is absent.
3. The cloud browser could not connect to the isolated local preview server (ERR_CONNECTION_REFUSED).

Therefore mobile/responsive rendering, actual keyboard/touch navigation, timer expiry, clipboard permission, storage migration in a live browser, and install/reopen while offline remain unverified. The service-worker mock is not a substitute.

## Exact remaining release work

1. Review each of the 385 question stems, keyed answers, explanations, every distractor, doses, thresholds, exceptions, source quote, COR, and LOE against the original guideline and correct all issues. Preserve question order/IDs and record the result on each question trace row.
2. Audit all 25 recommendation tables and their clinically relevant footnotes; all 24 numbered tables, 16 figures, each clinical algorithm, and relevant main-text decision points. Compare every recommendation to the corresponding question(s), including the population, endpoint, class/evidence, exceptions, dose, threshold, and decision branch. Add more questions where a source concept is untested and cite exact page/section/table/figure.
3. Independently inspect every one of the 75 inventory rows and update completeness evidence and exact question-ID mappings. Do not promote a source row to complete based only on a question link.
4. Run real-browser desktop/mobile testing for navigation, study scoring, timed exam and review, migration/persistence, bookmarks/notes, backup/restore, clipboard, theme, responsive layouts, and PWA offline installation and reopen.
5. Rebuild the release ZIP and report only after all criteria pass.

## Checkpoint use

Extract the app files and open index.html through a static HTTP server or GitHub Pages. See deployment-instructions.md. Continue from this package; do not replace the existing bank or renumber the established questions.
