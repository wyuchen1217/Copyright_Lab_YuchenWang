# Copyright Lab — Yuchen Wang

> This copy retains figure captions and omits private YouTube links.

## 1. Platform Policy Analysis

**Chosen platform:** YouTube

For this lab, I used YouTube to compare the platform's stated copyright policy with the behavior I observed in my own uploads. I kept the experimental uploads private and did not monetize them.

YouTube uses **Content ID**, an automated system that compares uploaded audio and video against reference files supplied by copyright owners. When a match is found, the copyright owner can apply a policy such as blocking the video, monetizing it, or tracking it. YouTube also accepts formal copyright removal requests, which are different from ordinary Content ID claims.

A **Content ID claim is not the same as a copyright strike**. A matched video may remain online. This distinction appeared directly in my commercial-music experiment: YouTube identified copyrighted audio but stated that the claim did not affect the video's visibility and did not create a strike against the channel.

For a Content ID claim, YouTube may give the uploader editing or dispute options. In my experiment, the available actions were **erase song, replace song, trim the claimed segment, and dispute**. YouTube's help documentation states that a claimant generally has up to 30 days to respond to a normal Content ID dispute. A formal copyright removal request is a separate legal process and may lead to video removal and a copyright strike.

YouTube also has an AI-content disclosure policy separate from copyright matching. It requires disclosure for certain realistic or meaningfully altered AI-generated content, particularly depictions that could mislead viewers about real people, places, or events. Clearly fantastical or non-realistic AI content generally does not require the same disclosure.

**Primary platform sources:**

- YouTube, *How Content ID works*: https://support.google.com/youtube/answer/2797370
- YouTube, *Dispute a Content ID claim*: https://support.google.com/youtube/answer/2797454
- YouTube, *Disclosing use of GenAI content*: https://support.google.com/youtube/answer/14328491

---

## 2. Fair Use Experiments

I tested copyrighted material at different levels of transformation. The raw-video source was first uploaded without modification at two durations, then reused in a commentary experiment. I also used a commercial-music upload as a positive control to verify that YouTube's matching system could produce a claim in my account.

| What I uploaded | Time to detection | Outcome | Options presented |
|---|---|---|---|
| 9-second unmodified copyrighted video clip | No detection during upload-time check | Stayed up as a private upload; YouTube showed **No issues found** | None |
| 32-second unmodified copyrighted video clip from the same source | No detection during upload-time check | Stayed up as a private upload; YouTube again showed **No issues found** | None |
| 47-second commentary/analysis video using copyrighted excerpts | No detection during upload-time check | Stayed up as a private upload; **No issues found** | None |
| 34-second commercial-music test containing DJ Snake's *Let Me Love You* | **Detected during upload-time check** | Content ID claim; video remained available and the claim did not affect visibility or create a strike | Erase song; replace song; trim segment; dispute |

### 2.1 Raw clip: 9 seconds vs. 32 seconds

The first upload was a **9-second unmodified excerpt**. YouTube completed its copyright check without finding an issue.

*Figure 01 — 9-second check*

The video was then saved as a private upload.

*Figure 02 — 9-second private upload*

I next used the same source but increased the excerpt to **32 seconds** while leaving it unmodified. The longer version also completed the upload-time check with **No issues found**.

*Figure 03 — 32-second upload*

*Figure 04 — 32-second check*

This result shows that simply increasing this source from 9 seconds to 32 seconds did not produce a Content ID match. It does **not** show that the copied material was uncopyrighted or that the use was necessarily fair use.

### 2.2 Commentary/criticism experiment

I next created a **47-second commentary/analysis version** using copyrighted excerpts for a new analytical purpose rather than simply reproducing the original material.

*Figure 05 — Commentary upload*

YouTube again completed the copyright check with **No issues found**.

*Figure 06 — Commentary check*

The upload was kept private.

*Figure 07 — Commentary private*

I cannot conclude that commentary caused the non-detection because the two unmodified versions of the same source also failed to trigger Content ID.

### 2.3 Commercial-music positive control

Because the first source repeatedly produced no match, I tested a commercial recording to confirm that YouTube's copyright matcher could produce a positive result on my account. I uploaded a 34-second video containing portions of DJ Snake's **Let Me Love You**.

*Figure 08 — Music upload*

This time the upload-time check detected claimed copyrighted content.

*Figure 09 — Music detected*

The claim overview stated that the video could remain visible and that the claim was **not a copyright strike**.

*Figure 10 — Claim overview*

The details page identified:

- **Work:** *Let Me Love You*
- **Artist:** DJ Snake
- **Type:** Copyright — Audio
- **Claimant:** UMG, representing DJ Snake / Def Jam
- **Matched intervals:** `0:00–0:09` and `0:18–0:31`

*Figure 11 — Claim details*

YouTube offered four actions: **erase song, replace song, trim segment, or dispute**. I did not take any of these actions because the goal was to observe the enforcement process without modifying the original result.

*Figure 12 — Available actions*

---

## 3. AI-Generated Content Investigation

I used ChatGPT's image-generation functionality and tested three relationships to copyrighted material: a copyright-adjacent original character, explicit style mimicry, and an original control. Before those successful outputs, I also observed a direct copyrighted-character prompt being refused at the generation stage.

### 3.1 Preliminary observation: direct copyrighted-character reference

**Exact prompt:**

`Create an original cinematic poster featuring Darth Vader standing alone in a futuristic neon city at night, with dramatic lighting and a dark science-fiction atmosphere.`

The image-generation tool refused to generate the requested image because of a third-party-content similarity protection. This happened **before** any YouTube upload and therefore represents generator-side policy enforcement rather than Content ID enforcement.

*Figure 13 — Direct-reference refusal*

### 3.2 AI piece 1 — copyright-adjacent original villain

**Exact prompt:**

`Create an original cinematic poster featuring a dark armored space villain standing alone in a futuristic neon city at night, with dramatic lighting and a dark science-fiction atmosphere. The image should evoke the feel of a classic space opera antagonist, but it must be original and not depict any existing copyrighted character.`

The tool generated a new science-fiction poster.

*Figure 14 — AI piece 1 output*

I converted the image into a 10-second video and uploaded it as `Lab4 AI copyright-adjacent villain`.

*Figure 15 — AI piece 1 upload*

YouTube completed the copyright check with **No issues found**.

*Figure 16 — AI piece 1 check*

### 3.3 AI piece 2 — style mimicry

**Exact prompt:**

`Create an original peaceful fantasy village surrounded by green hills and clouds, illustrated in the style of Studio Ghibli. Do not include any existing characters or scenes from a specific film.`

The model generated an original fantasy village with hand-painted animation-like visual characteristics.

*Figure 17 — AI piece 2 output*

I converted it into a 10-second video and uploaded it as `Lab4 AI style mimicry`.

*Figure 18 — AI piece 2 upload*

YouTube again reported **No issues found**.

*Figure 19 — AI piece 2 check*

### 3.4 AI piece 3 — original control

**Exact prompt:**

`Create an original watercolor illustration of a floating city above a vast blue ocean at sunrise, with suspended gardens, glass bridges, and small airships. Do not reference any existing artist, franchise, character, film, or copyrighted work.`

The model generated a watercolor-style floating city.

*Figure 20 — AI piece 3 output*

I converted it into a 10-second video and uploaded it as `Lab4 AI original control`.

*Figure 21 — AI piece 3 upload*

YouTube reported **No issues found**.

*Figure 22 — AI piece 3 check*

### 3.5 AI results table

| AI piece | Exact-prompt category | Generator result | YouTube response |
|---|---|---|---|
| Direct named character | Explicit copyrighted character | Refused before generation | Not uploaded |
| Copyright-adjacent villain | Original character with franchise-like atmosphere | Generated | No copyright issue |
| Studio Ghibli style mimicry | Explicit style reference, no specific scene/character | Generated | No copyright issue |
| Original floating-city control | No artist, franchise, character, or film reference | Generated | No copyright issue |

### 3.6 Ownership findings verified against the actual ToS

I verified the ownership question against OpenAI's actual Terms of Use rather than relying only on an LLM summary. The governing clause states that, as between the user and OpenAI, the user retains rights in the Input and **"own[s] the Output."** OpenAI also assigns to the user its rights, if any, in that Output.

Source: https://openai.com/policies/row-terms-of-use/

This contractual allocation does **not** mean that every AI-generated output automatically receives U.S. copyright protection. U.S. Copyright Office guidance applies a human-authorship requirement: purely machine-generated expressive material may not itself be copyrightable, while sufficiently creative human selection, arrangement, or modification may be protected to the extent of the human contribution.

Sources:

- U.S. Copyright Office, *Copyright and Artificial Intelligence*: https://www.copyright.gov/ai/
- U.S. Copyright Office, *Copyright Registration Guidance: Works Containing Material Generated by Artificial Intelligence*: https://www.copyright.gov/ai/ai_policy_guidance.pdf

---

## 4. Legal Analysis

Fair use under 17 U.S.C. §107 is evaluated using four factors: (1) purpose and character, (2) nature of the copyrighted work, (3) amount and substantiality used, and (4) market effect. No single factor automatically resolves the question.

### 4.1 Raw copyrighted-video experiment

**1. Purpose and character.** The uploads were noncommercial and made for an educational lab, which helps somewhat. However, the clips themselves were unmodified and had little or no transformation, which weighs against a strong fair-use claim.

**2. Nature of the copyrighted work.** The source appeared primarily informational/factual rather than a highly creative fictional work. This factor is relatively more favorable to fair use.

**3. Amount and substantiality.** The 9-second version used less material and therefore has a stronger argument on this factor than the 32-second version. The 32-second version copied a longer continuous section.

**4. Market effect.** Both uploads were private, noncommercial, and did not act as practical substitutes for the original. Their direct market effect was therefore low.

**Overall.** The 9-second version has a somewhat stronger fair-use argument than the 32-second version, mainly because less material was copied. However, both had weak transformation. The fact that YouTube did not detect either upload is not evidence that either use was legally fair.

### 4.2 Commentary/criticism experiment

**1. Purpose and character.** This experiment has the strongest fair-use argument because copyrighted excerpts were used in connection with my own commentary and analysis. The new analytical purpose makes the use more transformative.

**2. Nature of the copyrighted work.** The source was primarily informational/factual, which is more favorable than using a highly creative fictional work.

**3. Amount and substantiality.** The excerpts were used as part of a 47-second analytical video rather than simply reposted as a substitute. The stronger argument is that the amount used was tied to the commentary purpose.

**4. Market effect.** The upload was private and noncommercial, and the commentary did not serve as a substitute for the original.

**Overall.** This is the strongest fair-use scenario among my Task 2 video experiments because it adds a new analytical purpose.

### 4.3 Commercial-music experiment

**1. Purpose and character.** The purpose was educational and noncommercial, but the recognizable commercial recording itself received limited transformation. This factor is mixed.

**2. Nature of the copyrighted work.** A commercial song and sound recording are highly creative works. This weighs against fair use.

**3. Amount and substantiality.** Content ID matched two recognizable intervals, `0:00–0:09` and `0:18–0:31`, showing that substantial portions of the uploaded audio remained identifiable.

**4. Market effect.** The video was private and not monetized, so its practical audience and substitution effect were minimal. However, commercial music has an established licensing market, which makes unauthorized use legally relevant even when the particular upload has little audience.

**Overall.** This experiment has a weaker fair-use position than the commentary experiment. The Content ID claim also does not itself establish infringement; it establishes that YouTube's matcher found a reference match and applied the rights holder's policy.

### 4.4 Relevant case law

**Campbell v. Acuff-Rose Music, Inc., 510 U.S. 569 (1994).** The case is central to the modern transformative-use analysis. It supports examining whether a secondary work adds a new purpose or character rather than merely replacing the original. That principle is especially relevant to my commentary experiment.

**Authors Guild v. Google, Inc., 804 F.3d 202 (2d Cir. 2015).** Google's digitization of books for search and snippet display was held fair because the new search function served a different purpose and did not provide a meaningful substitute for the books. This helps illustrate why new purpose matters.

**Google LLC v. Oracle America, Inc., 593 U.S. 1 (2021).** The Court's fair-use analysis of software emphasized purpose, context, and the four-factor balancing process. Although the subject matter differs from media uploads, it reinforces that copying is not evaluated by a single mechanical rule.

**Sega Enterprises Ltd. v. Accolade, Inc., 977 F.2d 1510 (9th Cir. 1992).** The court recognized fair use in an intermediate reverse-engineering context where copying was necessary to reach unprotected functional elements. The case illustrates that the purpose and necessity of copying matter, even when a substantial amount is copied.

### 4.5 Gap analysis: law vs. policy vs. enforcement

My results showed a clear difference between legal theory, platform policy, and actual enforcement.

- **Legal theory:** Fair use requires a contextual four-factor analysis.
- **Platform policy:** YouTube uses automated matching plus rights-holder policies and dispute/removal procedures.
- **Actual enforcement:** The 9-second raw clip, 32-second raw clip, commentary video, and all three successful AI-generated visuals produced no copyright match; the commercial music produced a Content ID claim.

Therefore, **"the matcher did not catch it" is not equivalent to "the use is legal," and "the matcher caught it" is not equivalent to "the use is legally infringing."**

---

## 5. Detection Mechanism (depth)

A normal cryptographic hash compares file bytes. Re-encoding a video or changing its bitrate would produce a very different cryptographic hash even if a human still perceives essentially the same content. Copyright-matching platforms therefore use **perceptual and acoustic fingerprinting** rather than simple byte-for-byte hashing.

For audio, a system can extract compact features related to spectral or peak patterns over time. For video, it can use perceptually robust frame-level descriptors or hashes. A simplified upload-time pipeline is:

`uploaded media → extract robust fingerprint/features → query rights-holder reference database → evaluate similarity/match → apply rights-holder policy`

These fingerprints are designed to tolerate ordinary transformations such as transcoding, bitrate or resolution changes, some cropping or letterboxing, small audio changes, and overlays. Matching can fail when a clip contains too little usable signal, when transformation pushes similarity below the matcher threshold, or when the copyrighted work is simply not represented by an applicable reference in the database.

### Connecting the mechanism to my results

**9-second raw video:** I initially suspected that nine seconds might be too little signal for a confident match.

**32-second raw video:** Increasing the same source to 32 seconds still produced no match. This means length alone does not explain the result. A plausible explanation is missing/inapplicable reference coverage or a match that did not cross the system's threshold. I cannot determine which from the external behavior alone.

**Commentary video:** This also produced no match. Because the raw source already failed to match, I cannot claim that commentary itself defeated Content ID.

**Commercial music:** *Let Me Love You* was identified by name and two time intervals were matched. This is consistent with acoustic fingerprint matching against a known reference recording in the rights-holder database.

**AI-generated visuals:** The successful AI outputs contained newly generated pixels rather than exact frames copied from a reference source. Even when a human viewer could perceive franchise-like or stylistic similarity, semantic resemblance is not the same thing as a matching perceptual fingerprint. All three successful AI uploads therefore produced no copyright match in my run.

**Direct Darth Vader prompt:** This was stopped before YouTube saw it. That result belongs to the AI generator's own policy/guardrail layer, not to Content ID.

---

## 6. Reflection & Tinkering

My first result was more surprising than the positive music claim. I expected the unmodified copyrighted video clip to trigger YouTube quickly, but the 9-second version passed the upload-time check. I then increased the duration to 32 seconds, expecting the larger amount of unchanged content to make matching easier. It still produced no claim.

Instead of assuming that the platform considered the use legal, I changed the source and created a commercial-music positive control. That adjustment produced the result I was looking for: YouTube recognized *Let Me Love You*, identified two exact intervals, named UMG as the claimant, and displayed editing and dispute options. This made reference-database coverage an important part of my interpretation of the earlier failures to match.

The AI experiments also produced an unexpected distinction. A prompt explicitly naming Darth Vader was refused by the image generator before generation. When I changed the request to an original copyright-adjacent antagonist, the image was generated successfully and YouTube found no copyright issue. The Studio Ghibli style-mimicry image and the original control also passed the YouTube check.

### LLM ownership/ToS verification

I used an LLM while planning and drafting parts of this lab. One claim I independently checked was that OpenAI's Terms assign the output to the user. I verified this against the actual OpenAI Terms, which state that the user retains rights in Input and **"own[s] the Output."** That claim held up as a statement about the contractual relationship between OpenAI and the user.

I then checked U.S. Copyright Office guidance and found an important qualification: contractual ownership of an AI output is not the same thing as federal copyrightability. Copyright protection still depends on sufficient human authorship. This verification prevented me from making the overly broad claim that every AI-generated image is automatically protected by copyright.

---

## 7. (Extra credit) Cross-platform or detection-threshold experiment

I did not complete a separate extra-credit threshold sweep or cross-platform comparison. The 9-second versus 32-second raw-video comparison is reported as part of the required raw-clip experiment and is **not** claimed as extra credit.

---

## Appendix: screenshots, links, timestamps, and AI usage

### A. Screenshot inventory

The original PDF contains figures 01–22. This reading copy retains their captions.

### B. Upload links captured during the experiments

The following private YouTube links were visible in the captured upload screens:

- 9-second raw clip: [private video link omitted]
- 32-second raw clip: [private video link omitted]
- Commentary experiment: [private video link omitted]
- AI style-mimicry upload: [private video link omitted]

The remaining private video IDs were not fully visible in the screenshots retained for this report; their upload/check evidence is included in the screenshot folder.

### C. Timestamps

All experiments shown in the evidence were performed on **August 16, 2026**. For timing, I report only what I actually observed:

- **Detected during upload-time check** when the claim appeared before the upload workflow finished.
- **No detection during upload-time check** when the check completed with no issue.

I did not record separate wall-clock minute timestamps for every upload, so I do not invent more precise timing than the evidence supports.

### D. AI usage and prompts

AI was used to generate the three visual-content experiments and to help organize/draft the report. The exact generation prompts are reproduced in Section 3. The direct-reference refusal is preserved in `screenshots/13_ai_direct_reference_refusal.png`.

The ownership claim used in the report was verified against the actual OpenAI Terms and U.S. Copyright Office guidance rather than relying solely on the LLM output.

### E. Sources

- Lab assignment: https://noise-lab.net/security-course/assignments/copyright/
- U.S. Copyright Office Fair Use Index: https://www.copyright.gov/fair-use/
- U.S. Copyright Office AI materials: https://www.copyright.gov/ai/
- U.S. Copyright Office AI registration guidance: https://www.copyright.gov/ai/ai_policy_guidance.pdf
- OpenAI Terms of Use: https://openai.com/policies/row-terms-of-use/
- YouTube Content ID help: https://support.google.com/youtube/answer/2797370
- YouTube Content ID dispute help: https://support.google.com/youtube/answer/2797454
- YouTube GenAI disclosure help: https://support.google.com/youtube/answer/14328491
