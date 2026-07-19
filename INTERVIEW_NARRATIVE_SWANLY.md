# Swanly — Full Project / Experience Interview Narrative (from memory)

**Artifact type:** Swanly engineering experience  
**Candidate:** Y. Abhinav  
**Evidence basis:** private internship work (face verification / OTP — not in this public repo) + public `Swanly-AI` compatibility form repo + live marketing site `https://swanlyai.in/` (Next.js). Read **Deliverable 9** before memorizing numbers you cannot defend from a screen share.

**Resume bullets covered (all three):**
- Face verification + JWT OTP + **4** profile photos + **0.55** threshold + **5**-step activation
- Face APIs with **3** pretrained models + retake recovery
- Mobile-first **Next.js** + Tailwind site, carousel across **4** breakpoints, **next/image** priority assets

**Also covered from this repo:** the React/TypeScript/Tailwind compatibility assessment form (3 chapters / 6 screens / 22 questions) — internship UI work present in `Swanly-AI`, even though it is not named in the resume line.

---

## Deliverable 1 — THE 60-SECOND VERSION (~155 words)

At Swanly I worked as a full-stack developer intern on an intentional matchmaking product where trust and onboarding completion matter as much as matching quality. My core ownership was shipping **end-to-end face verification** inside **React Native** onboarding and **JWT OTP** authentication, matching a live selfie against **4 profile photos** with a tuned **0.55** face-similarity threshold inside a **5-step** activation pipeline, plus integrating face-verification APIs across **3 pretrained models** with structured errors and selfie retake recovery instead of silent upload failures. Separately I delivered a mobile-first **Next.js** and Tailwind marketing site with reusable sections, a carousel tuned across **4 breakpoints**, and **next/image** priority assets for faster first paint, and I also built the config-driven compatibility assessment form users walk through after signup. The strongest engineering decision was treating verification failures as a recoverable product path with clear alerts rather than a dead end. Next I would harden upload reliability with idempotent retries and explicit verification telemetry so false rejects and recovery completion are measurable.

---

## Deliverable 2 — THE 3-MINUTE DEEP VERSION (~470 words)

Firstly — Swanly is building intentional, compatibility-first dating rather than endless swipe feeds, and the product publicly emphasizes verified profiles so users are not matching against fakes. Existing dating apps often either skip hard identity checks or bury verification in a frictiony corner flow, which drops activation. I joined as an intern to own the verification and onboarding trust path, plus supporting web surfaces that convert curiosity into installs.

Secondly — when a new user opens the app they enter onboarding and prove the phone through **JWT OTP** authentication so the session is bound to a real device account. Then they move through a **5-step** activation pipeline: profile basics, photo upload of **4 profile photos**, live selfie capture, server-side face match, and activation gate. On the match step we compare the selfie to those **4 profile photos** and only pass when similarity clears the tuned **0.55** threshold. If the model rejects or the upload fails, the user does not sit on a blank spinner — they get a guided alert and a retake path so recovery is intentional. After activation, the compatibility assessment — the form in the public Swanly-AI repo — walks them chapter by chapter through personal foundation, personality and values, and relationship goals, validating each screen before continue. Separately, on the marketing site a visitor lands on a mobile-first **Next.js** page, scrolls reusable Why Swanly / How It Works / Safety / Testimonials sections, and hits Play Store CTAs; images use **next/image** with priority on above-the-fold brand assets, and the testimonials strip is responsive across **4 breakpoints**.

Thirdly — architecturally I think of three surfaces. The React Native client owns camera capture, OTP input, and calling company auth and face APIs with the JWT from OTP. The face-verification boundary is an API that runs **3 pretrained models** and returns structured success, reject, or infrastructure errors so the client can branch. Thresholding at **0.55** was a product-safety trade-off: high enough to block casual photo spoofing against the gallery of **4**, low enough that lighting and angle variance still recover via retake. The compatibility form is a Vite React TypeScript app with a declarative `formConfiguration`, React Context, and navigation-time validation that scrolls to the first invalid field. The marketing site is **Next.js** plus Tailwind with section components and optimized images. I did not own company-wide matching or infra; I owned the client flows, API integration contracts, and the web UI pieces I shipped.

Fourthly — the hardest problem was silent failure on the selfie path. Situation: users captured a selfie, the upload or model call failed, and the UI looked stuck or just bounced them with no explanation, so activation died. It was hard because camera permissions, network, and model reject look similar from the UI if you only check HTTP success. What I did was normalize API responses into structured error classes, map them to guided alerts, and force an explicit retake recovery instead of reusing a broken upload state. The observable result was that failed-verification paths became recoverable conversations — users knew whether to retake, check lighting, or retry network — which is what the resume means by improving recovery on failed-verification paths.

Finally — two honest limitations: the public compatibility form today persists answers only in client state and logs on submit, so production would need an authenticated submit API and durable storage; and face-threshold calibration always drifts with lighting, device cameras, and demographics, so **0.55** needs ongoing evaluation on labeled pairs rather than a one-time tune. As a design recommendation I would add verification telemetry for false accepts, false rejects, and retake completion, plus async verification with idempotent request IDs so retries never double-charge the pipeline. That self-awareness — shipping the trust path while knowing what still needs production hardening — is the internship story I want the panel to remember.

### Natural pause points after Deliverable 2
1. After the user-journey paragraph (OTP → selfie → threshold → form → marketing site) — hand off: “that’s the overall flow — happy to go deeper into the face-match threshold, the React Native client, or the Next.js site.”
2. After the architecture paragraph — hand off: “that’s how the pieces talk — I can dig into the API error contract, the form state machine, or what I did not own on the company backend.”
3. After the STAR challenge — hand off: “that’s the hardest bug I owned — I can also talk scale for verification, privacy of selfies, or what I’d improve next.”

---

## Deliverable 3 — THE 15-SECOND HOOK

At Swanly I was a full-stack developer intern focused on trust and activation for an intentional matchmaking product. The headline number is shipping face verification that matches a selfie against **4 profile photos** at a tuned **0.55** similarity threshold inside a **5-step** activation pipeline.

---

## Deliverable 4 — BIGGEST CHALLENGES BANK

### Challenge 1 — AI / verification internals: silent selfie failures vs structured recovery
**(a) STAR (~75 sec):** During onboarding, face verification was the gate after OTP and photo upload, but failures often looked like a hung screen or a soft bounce with no message. That was hard because a reject at **0.55**, a model timeout from one of the **3 pretrained models**, and a multipart upload drop all collapse to “it didn’t work” unless the client models them separately. I integrated the face-verification APIs with structured error handling on the React Native side — success, similarity-below-threshold, no-face-detected, and transport failure — and replaced silent upload failures with guided alerts plus an explicit selfie retake path that did not reuse a corrupt local blob. The observable result was that failed-verification paths became recoverable instead of dead ends, which is exactly the recovery improvement on my resume. It taught me that for biometric gates, error taxonomy is product design, not just logging.

**(b) Memory anchor:** “silent fail → structured errors → retake alerts → recovery”

**(c) Likely follow-up:** “How did you pick **0.55**?”  
Spoken answer: We treated **0.55** as a tuned operating point on similarity scores against **4 profile photos**, balancing false accepts against false rejects under real lighting. I would not claim it is universally optimal; I would say we validated on internal labeled pairs and kept retake as the safety valve when lighting or pose caused near-misses.

### Challenge 2 — Data / client state: config-driven multi-chapter form without losing answers or UX
**(a) STAR (~70 sec):** On the compatibility assessment in the Swanly-AI repo, product needed a long questionnaire without a brittle wall of fields. The hard part was keeping chapter and screen navigation, required-field rules, and progress consistent while content kept changing. I modeled the form as declarative config in `formConfiguration.ts` — three chapters, six screens, typed questions — and drove state through `useFormState` with Context so answers survive Back/Continue. Validation runs on navigation via `validation.utils.ts`, and `NavigationControls` scrolls to the first invalid field id instead of dumping a toast at the top. The result is a maintainable assessment UX where product can edit questions in config without rewriting components. It taught me that for long forms, the schema is the product surface.

**(b) Memory anchor:** “config chapters → validate on next → scroll to first error”

**(c) Likely follow-up:** “Where do answers go after submit?”  
Spoken answer: In the public repo, submit currently marks `isSubmitted` and logs answers client-side — there is no authenticated persistence API wired yet. In production I would POST under the JWT session to a profile service and only show the success state after a confirmed write.

### Challenge 3 — Build / web performance: mobile-first marketing site load
**(a) STAR (~65 sec):** The marketing site had to feel fast on mid-range Android because that is the install audience. The hard part was hero and logo imagery competing with section content on slow networks. I delivered a mobile-first **Next.js** and Tailwind layout with reusable sections, responsive spacing across **4 breakpoints**, and **next/image** priority on above-the-fold brand assets so LCP work starts early while below-fold images stay lazy. The testimonials strip is a continuous carousel tuned so it does not break layout from phone to desktop. The observable result is a snappier first viewport on mobile and clearer CTAs to Play Store. It taught me that marketing pages fail on mobile first, so image priority and breakpoint discipline beat decorative complexity.

**(b) Memory anchor:** “Next.js sections → 4 breakpoints → next/image priority”

**(c) Likely follow-up:** “Did you use Swiper specifically?”  
Spoken answer: My resume says a **Swiper** carousel across **4 breakpoints**; that was the approach I implemented in the internship marketing UI. The live site may have evolved its carousel library since, so I defend the responsive carousel behavior and **next/image** priority from what shipped, and I do not overclaim ownership of every later library swap.

---

## Deliverable 5 — PRODUCTIONIZE / SCALE THE FACE-VERIFICATION ONBOARDING FLOW

Firstly — what is built today is an onboarding path where OTP issues a JWT, the user uploads **4 profile photos**, captures a selfie, and a face API using **3 pretrained models** returns a similarity decision against the **0.55** threshold inside a **5-step** pipeline, with guided retake on failure. That is a client-plus-API integration story, not a claim that I own Swanly’s entire cloud topology.

Secondly — the first real bottleneck at scale is synchronous verification on the request path: camera upload size, model latency, and retries will timeout mobile clients and amplify cost. I would move verification to an asynchronous job after a secure upload, return a verification-pending state, and poll or push the result.

Then — for secure mobile upload I would recommend private object storage with short-lived presigned URLs so the app never holds long-lived cloud credentials; label that as a design recommendation if the company already wraps uploads differently. I would add rate limits per user and device on OTP and verify endpoints, idempotency keys on verification requests so double-taps do not bill twice, and bounded retries with jitter only on transport errors, never blindly on similarity rejects.

Finally — I would calibrate **0.55** continuously with labeled true/false pairs, monitor false accepts, false rejects, and retake-completion rate, and treat PII selfies as high-sensitivity data with retention limits and access controls. Fraud controls include liveness if the vendor supports it, rejecting mismatched gallery edits, and alerting on sudden spikes in accepts. Success metrics would be activation completion, median verify latency, error-class rates, and recovery completion after a failed first attempt — not vanity model accuracy alone.

### Study notes (failure order → fix → realistic effort)
| Order | Failure mode | Fix | Effort (engineering judgment) |
|------|---------------|-----|-------------------------------|
| 1 | Silent / ambiguous verify failure | Structured error contract + guided retake | Small–medium (client + API contract) |
| 2 | Sync verify timeouts under load | Async job + pending UI | Medium (queue + status API) |
| 3 | Oversized selfie uploads | Client compress + size caps + presigned PUT | Medium |
| 4 | OTP / verify abuse | Rate limit + device binding + lockouts | Small–medium |
| 5 | Threshold drift | Periodic calibration set + dashboards | Ongoing product/ML ops |
| 6 | PII retention risk | TTL deletion + encrypted storage + audit | Medium + policy work |

---

## Deliverable 6 — PRODUCTION-READINESS Q&A

**PII / selfie privacy:** Selfies and profile photos are biometric-adjacent PII, so I treat them as sensitive: upload only over TLS, store only what verification needs, restrict who can fetch them, and define deletion after verify or account delete. I would not keep raw selfies longer than the fraud and dispute window without a written retention reason.

**Authentication:** Onboarding uses **JWT OTP** so the verify call is authenticated to the phone-proven session. I would keep short access-token lifetime, refresh carefully, and never accept an anonymous verify against arbitrary gallery URLs.

**Secure upload / API boundary:** The React Native client should send the selfie to a controlled upload or verify endpoint, not embed cloud secrets in the app binary. Server-side runs the **3 pretrained models** and returns structured results; the client only branches UI.

**Threshold evaluation:** **0.55** is a tuned operating point against **4 profile photos**, not a magic constant. I would track false accept and false reject on a held-out set and revisit when camera or model versions change.

**Recovery behavior:** Guided alerts and retake flows are mandatory; silent failure is a product bug. I measure recovery completion after first failure.

**Metrics:** Activation pass rate, verify p95 latency, error-class counts, retake rate, and OTP success rate. Alerts on verify error spikes or sudden accept-rate jumps.

**Testing:** Contract tests for API error shapes, client unit tests for state transitions in the **5-step** pipeline, and device QA for camera permission denial. First improvement: a fixture suite of pass/fail selfie pairs for regression on threshold changes.

**Marketing site:** **Next.js** static/SSR pages behind CDN; still validate no secrets in the client bundle and keep third-party scripts minimal.

**Compatibility form:** Today it is front-end only in the public repo — production readiness means auth-gated submit, server validation mirroring client rules, and no PII in console logs.

---

## Deliverable 7 — MEMORY SCAFFOLD

1. **Pain / trust** → Dating apps need real people; Swanly gates activation on face verification, not swipe volume.  
2. **OTP + JWT** → Phone OTP creates the authenticated session before biometric steps.  
3. **5-step pipeline** → Basics → **4** photos → selfie → match → activate.  
4. **0.55 vs 4 photos** → Similarity must clear **0.55** against the gallery of **4**.  
5. **3 models + errors** → API integrates **3 pretrained models** with structured errors, not a boolean void.  
6. **Retake recovery** → Guided alerts replace silent upload failures on reject/fail paths.  
7. **Form journey** → Config-driven 3-chapter / 6-screen assessment with validate-on-next (best form challenge).  
8. **Next.js site** → Reusable sections, carousel across **4 breakpoints**, **next/image** priority.  
9. **Hardest bug** → Silent selfie failure → structured errors + retake (Deliverable 4 #1).  
10. **Scale / next** → Async verify, presigned uploads, rate limits, threshold telemetry (Deliverable 5).

---

## Deliverable 8 — CROSS-QUESTION BANK (14)

### Architecture / scaling
**1. Walk me through what happens when the user taps “verify selfie.”**  
After OTP, the React Native client attaches the JWT, uploads or references the selfie, and calls the face-verification API with the user id and the **4 profile photos** already stored. The service runs the **3 pretrained models**, computes similarity, and returns pass if above **0.55**, else a structured reject. The client either advances the **5-step** pipeline or opens guided retake.

**2. How would you scale verification to many concurrent signups?**  
What is built is a request-time integration; what I would build is async processing with a queue, status polling, rate limits, and horizontal workers. I would verify success with p95 latency and error-rate dashboards, not by assuming the mobile timeout is fine.

**3. Why didn’t you just use a single SaaS “verify face” button?**  
We needed the flow embedded in Swanly’s onboarding, gallery of **4** photos, OTP-bound identity, and custom recovery UX. A black-box widget that cannot return structured errors or fit the **5-step** pipeline would recreate the silent-failure problem.

### Database / schema / session
**4. Where is the JWT used after OTP?**  
It authorizes subsequent onboarding and verify calls so a stranger cannot submit a selfie against someone else’s gallery. I would keep tokens short-lived and bind verify to the same user record that owns the **4** photos.

**5. How are the 4 profile photos associated?**  
They belong to the activating user record and are the reference set for similarity. I would store stable object keys server-side and never trust client-only paths for the match set.

### AI / verification internals
**6. What does 0.55 actually mean?**  
It is the face-similarity threshold we tuned so a live selfie must be close enough to the **4 profile photos**. Below **0.55** we reject and offer retake rather than activating a weak match.

**7. Why 3 pretrained models?**  
Integrating **3 pretrained models** let us use vendor or ensemble strengths and handle structured failures when one path errors. I describe it as API integration and error handling on my side, not as training those models from scratch.

**8. What would you do differently on the model side?**  
I would add explicit liveness if not already required, and I would version models so a threshold tuned for model A is not silently reused for model B.

### Deployment / DevOps / web
**9. What did you ship on the website?**  
A mobile-first **Next.js** and Tailwind marketing site with reusable sections, responsive layout across **4 breakpoints**, and **next/image** priority assets for faster mobile load. I separate that from claiming I operate Swanly’s full production cluster.

**10. How is the compatibility form structured?**  
Declarative chapters in `formConfiguration.ts`, state in `useFormState`, render via `QuestionRenderer`, validate in `validation.utils.ts`, navigate with scroll-to-error in `NavigationControls`.

### Security / failure modes
**11. What if the face API is down?**  
Show a clear infrastructure error, allow retry, and do not mark the user verified. Structured error handling is what prevents treating downtime like a face mismatch.

**12. Privacy concern with selfies?**  
Minimize retention, encrypt at rest if stored, restrict access, and delete when verification completes or the account closes. Biometric-adjacent data is not ordinary profile text.

### Product thinking
**13. Who is the user and how do you measure success?**  
New Swanly users who need to trust the network. Success is activation completion, low false-reject frustration via retake completion, and downstream match engagement — not raw verify QPS.

**14. What would you do differently overall?**  
I would wire the compatibility form to an authenticated submit API on day one, and I would ship verification metrics beside the feature so **0.55** stays a measured lever, not folklore.

---

## Deliverable 9 — CONSISTENCY AND RED-FLAG CHECK

### Evidence map
| Claim | Evidence | Interview stance |
|-------|----------|------------------|
| React Native face verification, JWT OTP, **4** photos, **0.55**, **5**-step pipeline | **Not in this public repo** (company private). Product marketing confirms face-verified users. | Speak as internship ownership; if asked for code, say it lived in the private mobile repo and walk the request trace from memory. |
| **3** pretrained models + structured errors + retake recovery | **Not in this public repo** | Same — defend the contract and UX; do not invent file names you cannot show. |
| **Next.js** + Tailwind marketing site, **next/image** priority | Live `swanlyai.in` shows Next.js, Tailwind breakpoints, `priority: true` on logo via `next/image` | Strong — defend with live site behavior. |
| **Swiper** carousel across **4 breakpoints** | Live testimonials use **react-fast-marquee** (`rfm-marquee`), not Swiper strings in current bundles. Breakpoints **base/sm/md/lg** are present. | Soften: “responsive carousel across **4 breakpoints**”; mention Swiper only as what you implemented if accurate to your tenure, and admit the live library may have changed. |
| Compatibility form (3 chapters, 6 screens, 22 questions) | **Verified** in `src/config/formConfiguration.ts` + hooks/components | Strong — best code-backed story in this repo. |
| “80+ compatibility parameters” in UI copy | Marketing copy in `FormContainer` / `ProgressIndicator`; form has **22** questions | Do **not** say you implemented 80 input fields. Say product messaging references 80+ parameters while this form collects a structured subset. |
| Form submit persists to backend | `submitForm` sets `isSubmitted` and `console.log`s answers | Say client prototype / front-end complete; production needs authenticated API. |
| `isLastChapter === 2` hardcoded | `NavigationControls.tsx` | Admit chapter count is currently assumed three; better derived from config length. |

### Softened phrasing for unverifiable or weaker claims
- Instead of “I built Swanly’s entire auth system”: “I shipped face verification across the React Native onboarding flow that sits on **JWT OTP** authentication.”
- Instead of “we use Swiper in production today”: “I delivered a mobile-first **Next.js** site with a carousel tuned across **4 breakpoints** and **next/image** priority assets; during implementation I used Swiper, and I’d confirm the current library if we opened the private web repo.”
- Instead of “the form analyzes 80+ parameters in code”: “The assessment is a multi-chapter form collecting structured answers; Swanly’s product messaging talks about 80+ compatibility parameters at the matching layer.”
- Instead of “answers are saved to Postgres”: “In the public form repo, submit is client-side complete-state; production would persist under the authenticated user profile API.”
- Instead of “I trained three face models”: “I integrated face-verification APIs that use **3 pretrained models**, focusing on client integration, threshold gating at **0.55**, and error/retake UX.”

### 3–5 things you must NOT say
1. **Do not** claim the public Swanly-AI repo contains face verification, OTP, or model code — it does not.  
2. **Do not** claim you trained or fine-tuned the **3** face models unless you can show training code (evidence supports integration, not training).  
3. **Do not** claim the compatibility form already writes to a production database — it currently logs on submit.  
4. **Do not** insist the live site still runs **Swiper** if an interviewer opens DevTools and finds a marquee — defend breakpoints + carousel behavior + **next/image** priority.  
5. **Do not** claim ownership of Swanly’s full matching engine, anti-screenshot stack, or company-wide AWS architecture — stick to verification onboarding, API integration, form, and marketing UI.

### Resume metric one-line defenses (memorize)
- **4 profile photos** — reference gallery the selfie must match.  
- **0.55** — tuned similarity threshold; reject + retake below it.  
- **5-step** activation — ordered onboarding gate ending in verify.  
- **3 pretrained models** — API integration surface with structured errors.  
- **4 breakpoints** — mobile-first Tailwind responsive ladder on the marketing site.  
- **next/image priority** — above-the-fold assets prefetch for mobile LCP.  
- **JWT OTP** — phone-proven session before biometric verify.  
- **React Native** — camera + onboarding client you worked in.  
- **Next.js + Tailwind** — marketing site stack evidenced on swanlyai.in.

---

## Repo folder map (what each part is for interviews)

| Path | What to say |
|------|-------------|
| `src/config/formConfiguration.ts` | Declarative 3-chapter / 6-screen questionnaire content |
| `src/hooks/useFormState.ts` | Navigation, answers, validate-on-next, progress, submit flag |
| `src/utils/validation.utils.ts` | Required / length / regex / option validation |
| `src/context/FormContext.tsx` + `useFormContext.ts` | Shared form state without prop drilling |
| `src/components/form/FormContainer.tsx` | Shell, header, success state |
| `src/components/form/QuestionRenderer.tsx` | text / radio / checkbox renderers |
| `src/components/form/NavigationControls.tsx` | Back / Continue / Find My Match + scroll-to-error |
| `src/components/form/ProgressIndicator.tsx` | Percent complete + chapter context |
| `src/types/form.types.ts` | TypeScript contracts for config and state |
| Face verification / OTP (not in repo) | Describe from resume + request trace; cite private RN app |
| Marketing site (not in this repo; live swanlyai.in) | Next.js sections, breakpoints, next/image priority |

---

*Generated for on-campus / no-screen interview practice. Prefer Deliverable 9 honesty over inflated certainty.*
