# Changelog

All notable changes to this project will be documented in this file.

## 2026-10-19 — Administrator-contact reCAPTCHA rollout

### Added

- Google reCAPTCHA Enterprise checkbox protection for the shared Contact Site Administrator modal across ten public pages, loaded when the modal opens.
- Server-side token and exact-hostname verification before email is sent; missing/invalid verification is rejected, and provider/configuration failures do not bypass protection.
- Separate Local, Staging, and Production keys, with replaceable private JSON configuration outside the web root and Git. Stable WHC PHP settings preserve production configuration across release-directory and symlink changes.
- Configuration templates, local setup tooling, security/DOM/negative HTTP checks, and a [maintenance and handover guide](docs/contact-admin-recaptcha.md).

### Fixed

- Replaced the original production Score site key with a Web/Checkbox key after Google displayed "Invalid key type." Only the protected production site-key value changed; the existing production API key and staging settings were retained.

### Verified

- Local validation recorded 30 PHP security checks, 112 DOM checks, eight negative/configuration HTTP checks, and a real message captured in Mailpit.
- The maintainer confirmed staging checkbox success, inbox delivery, and rejection of submissions without verification, then reported successful production testing after the key correction.
- Independent Google metadata inspection confirmed the live production Web/Checkbox key, Balanced challenge setting, domain verification, and `greenlandrecreational.com` domain in GRASP project `grasp-511222`.
- WHC authentication and invalid-token rejection passed; production and staging reject missing-token submissions with HTTP 422. Two simulated releases preserved the production PHP connection.
- Feature PR [#251](https://github.com/eapostol/grasp-registration-form/pull/251) and production release PR [#256](https://github.com/eapostol/grasp-registration-form/pull/256) were merged. Automated checks did not send production email; production browser results are maintainer-reported.

### Follow-up

- If not already covered manually, check narrow screens, nested pages, cancellation/reopening, and expiration/retry behavior.
- Monitor verification errors and Google usage/quota. The original Score key remains intact: the inspected daily metrics ended October 18, before its creation, so zero counts do not establish that deletion is safe.

------------------------------------------------------------------------

## [v1.6.0] - 2026-02-25

### 🎯 Scope

Finalized **Phase 8E** spacing stabilization for:

- Safe Arrival, Dismissal & Sun Safety (PDF only)

Applied to:

- TCPDF Enrollment attachment

------------------------------------------------------------------------

### ✨ Added

- Controlled pt-based spacing system (6pt–7pt)
- PDF-only inline layout overrides replacing `<p>` blocks
- Bold restoration for “Thank you for your ongoing support and understanding.”

------------------------------------------------------------------------

### 🔁 Changed

- Replaced remaining TCPDF `<p>` blocks with:
  - Inline `<span>` structures
  - Tight `<div>` blocks with controlled line-height
- Tightened spacing before:
  - Thank You line
  - Shade section
  - Smog Alerts section
  - Sunscreen Arrangement table row
- Corrected typo:
  - “miss directed” → “misdirected”

------------------------------------------------------------------------

### 🛠 Fixed

- Overlapping text caused by insufficient spacer height
- Cascading paragraph spacing regressions
- Excess vertical whitespace (~2 line heights) across multiple boundaries
- Border displacement caused by paragraph bottom spacing

------------------------------------------------------------------------

### 📐 Layout Standardization

Established a repeatable spacing control pattern for TCPDF:

- Avoid `<p>` inside PDF policy blocks
- Use `<span>...</span><br>` for inline flow
- Use controlled pt-based spacer divs for predictable vertical rhythm

------------------------------------------------------------------------

### ✅ Verified

- No regression in:
  - Table borders
  - Signature blocks
  - Email body rendering
- Stable spacing across entire Sun Safety section
- Consistent 0.5–1 line height vertical rhythm

------------------------------------------------------------------------

### 🚀 Deployment

Merged via standard workflow:

working → develop → main

GitHub Actions deployment successful.
