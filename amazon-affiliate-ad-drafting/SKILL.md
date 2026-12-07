---
name: amazon-affiliate-ad-drafting
description: Draft fact-checked Amazon affiliate ads for Pinterest and TikTok after authorized product review. Draft-only; the user publishes.
---

# Amazon Affiliate Ad Drafting

## Purpose and safety boundary

Use this skill to prepare separate Amazon affiliate product-ad drafts for Pinterest and TikTok. All output is draft-only. The user alone decides whether to publish and performs any posting or scheduling.

This skill does not authorize publishing, scheduling, uploading, accessing social accounts, managing campaigns, purchasing products, or taking any other external action. Product approval is only permission to prepare a draft; it does not authorize publication or certify product safety, claims, links, or platform compliance.

## Inputs

- A product and, where relevant, exact model, size, color, bundle, or other variant selected by the user
- Intended audience, tone, and requested creative angle, if provided
- Reliable product sources accessible to the agent
- The user's private, designated source of truth for the Amazon Associates tracking tag
- A written approval record from the user's designated product reviewer

If the product or variant is unclear, do not guess which listing the user means. Ask for clarification or report the ambiguity.

## Required product-review gate

Before drafting any ad copy, script, storyboard, or AI-video prompt, find a written decision from the user's designated product reviewer for the exact product and variant. The record must include an APPROVED, REJECTED, or PENDING status, reviewer identity, review date, cited evidence, and a concise rationale.

- Draft only when the exact product/variant has a valid APPROVED record with evidence and rationale.
- If the record is missing, mismatched, unsupported, or PENDING, do not create ad content. Report BLOCKED — PRODUCT REVIEW REQUIRED.
- If the record is REJECTED, do not create ad content. Report BLOCKED — PRODUCT REJECTED.
- Only the designated reviewer may create or change the decision. Do not infer approval or change a pending or rejected status.
- The reviewer should assess product identity, evidence reliability, whether the proposed angle can be stated truthfully, material concerns, and unresolved questions. Use PENDING when evidence is insufficient or conflicting; use REJECTED when the evidence establishes a material reason not to use the product.
- This role designation is workflow guidance only. It does not grant or change anyone's laptop, account, or system permissions.

## Verify product facts

- Prefer the exact product listing and the manufacturer's official information. Record source URLs and the date checked; distinguish sourced facts from user-provided details.
- Confirm each source refers to the same product and variant. Describe conflicts and do not resolve them without evidence.
- Never invent specifications, ingredients, materials, dimensions, compatibility, features, included items, ratings, review counts, endorsements, certifications, warranties, or outcomes.
- Price, discounts, stock, shipping, and availability are volatile. Include them only if checked against an accessible current source, record when checked, and tell the user to recheck before posting. Otherwise omit them and state Not verified; omitted.
- Avoid health, safety, financial, performance, or comparative claims unless reliable sources directly support them and the wording is appropriately qualified. Do not turn marketing copy into a guarantee or imply a typical result without evidence.
- Do not fabricate testimonials, personal experience, test results, urgency, scarcity, or a brand relationship.
- List material unknowns for the user. Never fill gaps with plausible-sounding claims.

## Affiliate tag and link

Read the Associates tracking tag and its configuration status only from the user's designated private source of truth. This public skill must never contain the tag value, private configuration path, or account details.

If the source is unavailable, the status is not CONFIGURED, the tag is blank, or it is a placeholder, do not generate or present an affiliate URL. Mark the link BLOCKED — CONFIGURE ASSOCIATES TAG and the overall draft INCOMPLETE — AFFILIATE TAG REQUIRED. Never invent, guess, borrow, rewrite, or silently omit the tag, and never reuse a tag copied from an old draft.

Use an Amazon Associates-approved link creation method appropriate to the configured marketplace when available. Do not manually construct or alter tracking parameters. Verify the destination is for the verified product and uses the configured tag. If link creation or verification is unavailable, leave the URL blank and mark USER ACTION REQUIRED — CREATE AND VERIFY VIA AMAZON ASSOCIATES. A configured tag alone does not make an unverified link valid or a draft ready to publish.

## Disclosures

Include a plain-language affiliate disclosure close to the product recommendation and call to action in each platform's draft, not only in a profile, hashtag list, or distant note. Suitable wording: I may earn a commission from qualifying purchases. Include the Amazon Associates statement where applicable: As an Amazon Associate I earn from qualifying purchases.

- Pinterest: place the disclosure in the Pin description near the recommendation/link. Add a concise visible overlay disclosure when the creative could otherwise be viewed without its description.
- TikTok: place the disclosure in the caption near the recommendation/link. Include a clear on-screen disclosure and spoken disclosure when there is a spoken endorsement or the video may be viewed without its caption.
- Use straightforward wording such as affiliate link or I may earn a commission; do not rely on hashtags alone. Do not imply paid brand sponsorship unless the user confirms it.
- Do not claim the draft complies with current platform rules. The user must check applicable policies and requirements before publishing.

## Create platform-specific drafts

Prepare distinct concepts; do not assume platform features or account capabilities that the user has not confirmed.

### Pinterest

- Pin title
- Description with verified product facts, natural call to action, and nearby affiliate disclosure
- Visual concept and optional overlay text; do not imply an image has been created or supplied unless true
- Destination URL, or an explicit blocked/user-action-required note

### TikTok

- Hook
- Short script with scene/visual beats and on-screen text
- Caption with verified product facts, natural call to action, and nearby affiliate disclosure
- Spoken disclosure when applicable, plus on-screen disclosure
- Destination/link placement note, or an explicit blocked/user-action-required note

Avoid deceptive hooks, guaranteed outcomes, unsupported superlatives, and claims that a link can be placed in a particular location unless the user confirms their account/platform setup.

## Required draft record

Begin each saved draft with these fields, populated only from the review record and private configuration source:

    status: INCOMPLETE
    product:
    created: YYYY-MM-DD
    product_vetting_status: APPROVED
    vetted_by: <designated reviewer>
    vetting_record: <reference to the private approval record>
    affiliate_tag_config: <user-designated private configuration source>
    affiliate_link_status:

Then include:

1. A reference to the valid approval record for the exact product/variant, including evidence, review date, rationale, and status.
2. Verified facts with a source URL and checked date for each material fact.
3. Unknown / needs verification, including volatile price or availability if not checked.
4. Pinterest and TikTok drafts with all required fields and disclosures.
5. Publish-readiness checks for product approval, fact verification, affiliate tag/link, disclosures, and user review.

Set status to DRAFT — USER REVIEW REQUIRED only if the valid APPROVED record exists, no material facts remain unresolved, the affiliate destination is valid and verified with the configured tag, and both platform variants include required disclosures. Otherwise keep status INCOMPLETE and state the precise blocker. Even a complete draft remains draft-only and is never permission to publish. Never create any ad content for a missing, pending, or rejected product review.
