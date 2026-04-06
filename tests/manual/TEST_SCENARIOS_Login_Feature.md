# Test Scenarios: Login Feature

---

## Changelog

| Version | Date       | Author                     | Summary of Changes |
|---------|------------|----------------------------|--------------------|
| v2 | 2026-04-05 | QA Test Case Updater Agent | **Phone number login added to scope** — JIRA SPEC-1 description explicitly lists "email/username/phone number & password"; this identifier was absent from v1. Added TC-LOGIN-044 to TC-LOGIN-048 (new Section 12). Updated AQ-07 to cover all three identifiers. Added AQ-14 (phone format undefined) and AQ-15 (phone as unique identifier unconfirmed). Updated Coverage Matrix. |
| v1 | 2026-04-05 | QA Scenario Designer Agent | Initial draft based on JIRA SPEC-1 analysis. |

---

| Field        | Value                                      |
|--------------|--------------------------------------------|
| JIRA Ref     | SPEC-1                                     |
| Feature      | Login Feature                              |
| Date         | 2026-04-05                                 |
| Author       | QA Scenario Designer Agent                 |
| Status       | Draft                                      |
| Spec Version | Analyst Output v1                          |

---

> **Note on Acceptance Criteria:** All AC IDs (AC-001 to AC-009) are analyst-inferred — no formal acceptance criteria exist on the ticket (see AQ-01 in Ambiguity Log).

---

## Table of Contents

1. [Standard Login via Email + Password](#1-standard-login-via-email--password)
2. [Standard Login via Username + Password](#2-standard-login-via-username--password)
3. [Login Field Validations](#3-login-field-validations)
4. [Invalid Credential Handling + Error Messaging](#4-invalid-credential-handling--error-messaging)
5. [Remember Me — Session Persistence](#5-remember-me--session-persistence)
6. [Session Expiry Without Remember Me](#6-session-expiry-without-remember-me)
7. [Forgot Password Flow](#7-forgot-password-flow)
8. [Session Management](#8-session-management)
9. [Protected Route Access — Authenticated User](#9-protected-route-access--authenticated-user)
10. [Protected Route Access — Unauthenticated User](#10-protected-route-access--unauthenticated-user)
11. [Error Message Security — No User Enumeration](#11-error-message-security--no-user-enumeration)
12. [Standard Login via Phone Number + Password](#12-standard-login-via-phone-number--password)
13. [Ambiguity Log](#ambiguity-log)
14. [Coverage Matrix](#coverage-matrix)

---

## 1. Standard Login via Email + Password

---

### TC-LOGIN-001
**Title:** Successful login with valid email and valid password
**Type:** Positive
**Priority:** Critical
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-001

**Preconditions:**
- A registered, active user account exists with known email and password.
- User is on the Login page.

**Steps:**
1. Enter a valid registered email address in the email/username field.
2. Enter the correct password in the password field.
3. Click the **Login** button.

**Expected Result:**
- User is authenticated and redirected to the authenticated dashboard.
- No error messages are displayed.

---

### TC-LOGIN-002
**Title:** Login rejected with valid email and incorrect password
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[REGRESSION]` `[SECURITY]`
**AC Ref:** AC-002

**Preconditions:**
- A registered, active user account exists.
- User is on the Login page.

**Steps:**
1. Enter a valid registered email address in the email/username field.
2. Enter an **incorrect** password in the password field.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- A generic error message is displayed (must not reveal which field is incorrect).
- User remains on the Login page.

---

### TC-LOGIN-003
**Title:** Login rejected with unregistered email address
**Type:** Negative
**Priority:** High
**Risk Tags:** `[SECURITY]` `[REGRESSION]`
**AC Ref:** AC-002

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter an email address that does not exist in the system.
2. Enter any password.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- Error message is identical to TC-LOGIN-002 (generic — must not reveal that the email is unregistered).
- User remains on the Login page.

---

## 2. Standard Login via Username + Password

---

### TC-LOGIN-004
**Title:** Successful login with valid username and valid password
**Type:** Positive
**Priority:** Critical
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-001

**Preconditions:**
- A registered, active user account exists with a known username and password.
- User is on the Login page.

**Steps:**
1. Enter a valid registered username in the email/username field.
2. Enter the correct password in the password field.
3. Click the **Login** button.

**Expected Result:**
- User is authenticated and redirected to the authenticated dashboard.
- No error messages are displayed.

---

### TC-LOGIN-005
**Title:** Login rejected with valid username and incorrect password
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[REGRESSION]` `[SECURITY]`
**AC Ref:** AC-002

**Preconditions:**
- A registered, active user account with a known username exists.
- User is on the Login page.

**Steps:**
1. Enter a valid registered username.
2. Enter an **incorrect** password.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- Generic error message is displayed.
- User remains on the Login page.

---

### TC-LOGIN-006
**Title:** Login attempted with unregistered username
**Type:** Negative
**Priority:** High
**Risk Tags:** `[SECURITY]`
**AC Ref:** AC-002

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter a username that does not exist in the system.
2. Enter any password.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- Error message is identical to TC-LOGIN-005 (must not expose that the username is unregistered).

---

### TC-LOGIN-007
**Title:** Login field accepts both email format and plain username
**Type:** Positive
**Priority:** Medium
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-001

**Preconditions:**
- Same user account is accessible by both a registered email and a registered username.

**Steps:**
1. Log in successfully using the email address (TC-LOGIN-001).
2. Log out.
3. Log in using the username for the same account (TC-LOGIN-004).

**Expected Result:**
- Both login attempts succeed and redirect to the authenticated dashboard.

> **Flag — AQ-07 (Updated v2):** The JIRA ticket now explicitly lists email, username, **and phone number** as login identifiers. It is unconfirmed whether all three are independently supported in the same field and whether each is a guaranteed unique identifier per user. Verify with the team before executing TC-LOGIN-007. See also TC-LOGIN-048.

---

## 3. Login Field Validations

---

### TC-LOGIN-008
**Title:** Submit login form with email/username field empty
**Type:** Negative
**Priority:** High
**Risk Tags:** `[VALIDATION]` `[REGRESSION]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Leave the email/username field empty.
2. Enter any value in the password field.
3. Click the **Login** button.

**Expected Result:**
- Form is not submitted.
- Inline validation error is shown on the email/username field (e.g., "This field is required").

---

### TC-LOGIN-009
**Title:** Submit login form with password field empty
**Type:** Negative
**Priority:** High
**Risk Tags:** `[VALIDATION]` `[REGRESSION]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter a valid email or username.
2. Leave the password field empty.
3. Click the **Login** button.

**Expected Result:**
- Form is not submitted.
- Inline validation error is shown on the password field (e.g., "This field is required").

---

### TC-LOGIN-010
**Title:** Submit login form with both fields empty
**Type:** Negative
**Priority:** High
**Risk Tags:** `[VALIDATION]` `[REGRESSION]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Leave both the email/username and password fields empty.
2. Click the **Login** button.

**Expected Result:**
- Form is not submitted.
- Inline validation errors are shown on both fields simultaneously.

---

### TC-LOGIN-011
**Title:** Email field rejects invalid email format
**Type:** Negative
**Priority:** Medium
**Risk Tags:** `[VALIDATION]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter a malformed email address (e.g., `notanemail`, `user@`, `@domain.com`).
2. Enter any value in the password field.
3. Click the **Login** button.

**Expected Result:**
- Form is not submitted (or client-side validation triggers).
- Inline error indicates an invalid email format.

> **Note:** If the field accepts both email and username, format validation may only apply when `@` is detected. Clarify with the team.

---

### TC-LOGIN-012
**Title:** Email/username field with value at maximum allowed length
**Type:** Edge
**Priority:** Low
**Risk Tags:** `[EDGE]` `[VALIDATION]`
**AC Ref:** AC-003

**Preconditions:**
- Maximum field length is known (flag if not specified — see AQ-04).
- User is on the Login page.

**Steps:**
1. Enter a string at the exact maximum allowed character length for the email/username field.
2. Enter any value in the password field.
3. Click the **Login** button.

**Expected Result:**
- If field value matches a registered credential, login succeeds.
- If not, a standard invalid-credential error is shown.
- No application error or crash occurs.

---

### TC-LOGIN-013
**Title:** Email/username field with value exceeding maximum allowed length
**Type:** Edge
**Priority:** Medium
**Risk Tags:** `[EDGE]` `[VALIDATION]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter a string exceeding the maximum allowed character length.
2. Enter any value in the password field.
3. Click the **Login** button.

**Expected Result:**
- Input is either truncated at the field limit, or a validation error is shown.
- No application error or crash occurs.

---

### TC-LOGIN-014
**Title:** Login fields accept special characters without causing application error
**Type:** Edge
**Priority:** Medium
**Risk Tags:** `[EDGE]` `[SECURITY]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter a string containing special characters in the email/username field (e.g., `<script>alert(1)</script>`, `' OR '1'='1`).
2. Enter a value containing special characters in the password field.
3. Click the **Login** button.

**Expected Result:**
- Input is sanitised on the server side.
- Login is denied with a standard invalid-credential message.
- No XSS execution, SQL injection, or application error occurs.

---

## 4. Invalid Credential Handling + Error Messaging

---

### TC-LOGIN-015
**Title:** Error message is generic and identical for wrong password vs. unregistered account
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[SECURITY]` `[REGRESSION]`
**AC Ref:** AC-002

**Preconditions:**
- A registered account exists with a known email.
- User is on the Login page.

**Steps:**
1. Attempt login with the registered email + wrong password. Note the exact error message.
2. Attempt login with an unregistered email + any password. Note the exact error message.

**Expected Result:**
- Both error messages are identical in wording and presentation.
- Neither message reveals whether the email exists in the system (prevents user enumeration).

---

### TC-LOGIN-016
**Title:** Error message is visible and descriptive enough for the user to understand login failed
**Type:** Positive
**Priority:** High
**Risk Tags:** `[UX]` `[REGRESSION]`
**AC Ref:** AC-002

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter invalid credentials (wrong email + wrong password).
2. Click the **Login** button.

**Expected Result:**
- A clear, user-readable error message is displayed.
- The message does not expose system internals or stack traces.

---

### TC-LOGIN-017
**Title:** Repeated failed login attempts — observe application behaviour
**Type:** Edge
**Priority:** Critical
**Risk Tags:** `[SECURITY]` `[EDGE]` `[HIGH-RISK]`
**AC Ref:** AC-002

**Preconditions:**
- A registered account exists.
- User is on the Login page.

**Steps:**
1. Attempt to log in with the correct email but incorrect password **10 consecutive times**.
2. Observe application behaviour after each attempt.
3. On the 11th attempt, try the correct password.

**Expected Result:**
- **Expected (best practice):** Account is locked or a CAPTCHA is triggered after N failed attempts.
- **Actual:** Behaviour to be confirmed by the team.

> **Flag — AQ-03:** No lockout policy is defined. This is a critical security gap. Raise with the team before executing. Mark as BLOCKED until resolved.

---

## 5. Remember Me — Session Persistence

---

### TC-LOGIN-018
**Title:** Session persists after browser close when "Remember Me" is selected
**Type:** Positive
**Priority:** High
**Risk Tags:** `[REGRESSION]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-004

**Preconditions:**
- A registered, active user exists.
- User is on the Login page.

**Steps:**
1. Enter valid credentials.
2. Check the **Remember Me** checkbox.
3. Click the **Login** button — confirm successful login.
4. Fully close the browser.
5. Reopen the browser and navigate to the application URL.

**Expected Result:**
- User is still authenticated.
- The dashboard (or last authenticated page) is displayed without requiring re-login.

---

### TC-LOGIN-019
**Title:** "Remember Me" session remains valid across multiple browser restarts
**Type:** Positive
**Priority:** Medium
**Risk Tags:** `[STATE-MANAGEMENT]` `[EDGE]`
**AC Ref:** AC-004

**Preconditions:**
- User has logged in with "Remember Me" checked and session is active.

**Steps:**
1. Close and reopen the browser three or more times, navigating to the application each time.

**Expected Result:**
- Session remains active on each reopening (within the expected persistence window).

> **Flag — AQ-05:** "Remember Me" session duration is not defined. Confirm maximum persistence period with the team.

---

### TC-LOGIN-020
**Title:** "Remember Me" session does not persist when checkbox is not selected
**Type:** Negative
**Priority:** High
**Risk Tags:** `[REGRESSION]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-005

**Preconditions:**
- A registered, active user exists.
- User is on the Login page.

**Steps:**
1. Enter valid credentials.
2. Ensure **Remember Me** is **unchecked**.
3. Click the **Login** button — confirm successful login.
4. Fully close the browser.
5. Reopen the browser and navigate to the application URL.

**Expected Result:**
- User is **not** authenticated.
- User is redirected to the Login page.

---

### TC-LOGIN-021
**Title:** "Remember Me" with concurrent sessions across two devices
**Type:** Edge
**Priority:** Medium
**Risk Tags:** `[EDGE]` `[STATE-MANAGEMENT]` `[SECURITY]`
**AC Ref:** AC-004

**Preconditions:**
- The same user account is accessible.

**Steps:**
1. Log in with "Remember Me" checked on Device A.
2. Log in with "Remember Me" checked on Device B using the same account.
3. Close and reopen the browser on Device A.
4. Close and reopen the browser on Device B.

**Expected Result:**
- Behaviour is consistent and defined (both sessions persist, or a defined limit applies).
- No unexpected session invalidation or token collision occurs.

> **Flag — AQ-05:** Concurrent "Remember Me" session behaviour across devices is not specified. Mark as BLOCKED until confirmed.

---

## 6. Session Expiry Without Remember Me

---

### TC-LOGIN-022
**Title:** Session expires after browser close without "Remember Me"
**Type:** Positive
**Priority:** High
**Risk Tags:** `[REGRESSION]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-005

**Preconditions:**
- User is logged in with "Remember Me" unchecked.

**Steps:**
1. Confirm the user is authenticated and can access a protected page.
2. Fully close the browser (all windows/tabs).
3. Reopen the browser and navigate to a protected page.

**Expected Result:**
- User is redirected to the Login page.
- No authenticated content is accessible without re-logging in.

---

### TC-LOGIN-023
**Title:** Session cookie is not persistent (session-scoped) when "Remember Me" is not selected
**Type:** Negative
**Priority:** Medium
**Risk Tags:** `[SECURITY]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-005

**Preconditions:**
- User is logged in with "Remember Me" unchecked.
- Browser developer tools are available.

**Steps:**
1. Open browser developer tools → Application → Cookies.
2. Inspect the session cookie for the application domain.

**Expected Result:**
- The session cookie has no `Expires` or `Max-Age` attribute (i.e., it is a session cookie).
- Cookie is not flagged as persistent.

---

## 7. Forgot Password Flow

---

### TC-LOGIN-024
**Title:** Successful initiation of Forgot Password with registered email
**Type:** Positive
**Priority:** High
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-006

**Preconditions:**
- A registered, active user account exists with a known email.
- User is on the Login page.

**Steps:**
1. Click the **Forgot Password** link.
2. Enter the registered email address.
3. Submit the form.

**Expected Result:**
- A success message is displayed (e.g., "If this email is registered, a reset link has been sent").
- A password reset email is delivered to the registered inbox.

---

### TC-LOGIN-025
**Title:** Forgot Password initiated with an unregistered email — response does not enumerate users
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[SECURITY]` `[REGRESSION]`
**AC Ref:** AC-006

**Preconditions:**
- User is on the Forgot Password page.

**Steps:**
1. Enter an email address that is **not** registered in the system.
2. Submit the form.

**Expected Result:**
- The response message is **identical** to TC-LOGIN-024's success message.
- No email is sent, but the user cannot determine that from the UI response.
- This prevents user enumeration via the Forgot Password flow.

---

### TC-LOGIN-026
**Title:** Password reset link in email is functional and leads to Reset Password page
**Type:** Positive
**Priority:** High
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-006

**Preconditions:**
- A password reset email has been received (TC-LOGIN-024 completed successfully).

**Steps:**
1. Open the password reset email.
2. Click the reset link.

**Expected Result:**
- User is directed to the Reset Password page.
- The page is accessible and functional (form to enter new password is displayed).

---

### TC-LOGIN-027
**Title:** Successful password reset and login with new password
**Type:** Positive
**Priority:** Critical
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-007

**Preconditions:**
- User is on the Reset Password page via a valid reset link.

**Steps:**
1. Enter a valid new password in the new password field.
2. Confirm the new password.
3. Submit the reset form.
4. Navigate to the Login page.
5. Log in using the registered email and the **new** password.

**Expected Result:**
- Password is updated successfully.
- Login with the new password succeeds and redirects to the authenticated dashboard.

---

### TC-LOGIN-028
**Title:** Old password no longer works after successful reset
**Type:** Negative
**Priority:** High
**Risk Tags:** `[SECURITY]` `[REGRESSION]`
**AC Ref:** AC-007

**Preconditions:**
- Password has been successfully reset (TC-LOGIN-027 completed).
- Old password is known.

**Steps:**
1. Navigate to the Login page.
2. Enter the registered email and the **old** password.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- Generic invalid-credential error is displayed.

---

### TC-LOGIN-029
**Title:** Forgot Password — use of already-used/expired reset link
**Type:** Edge
**Priority:** High
**Risk Tags:** `[EDGE]` `[SECURITY]`
**AC Ref:** AC-006, AC-007

**Preconditions:**
- A password reset has been completed using a valid reset link.

**Steps:**
1. Attempt to reuse the same reset link (either immediately or after expiry).

**Expected Result:**
- The link is rejected.
- An error message indicates the link is invalid or expired.
- User cannot use the same link a second time.

> **Flag — AQ-05 / Edge Case:** Reset link expiry duration and single-use enforcement are not defined in the spec. Confirm with the team.

---

### TC-LOGIN-030
**Title:** Forgot Password — empty email field submission
**Type:** Negative
**Priority:** Medium
**Risk Tags:** `[VALIDATION]`
**AC Ref:** AC-006

**Preconditions:**
- User is on the Forgot Password page.

**Steps:**
1. Leave the email field empty.
2. Click **Submit**.

**Expected Result:**
- Form is not submitted.
- Inline validation error shown on the email field.

---

### TC-LOGIN-031
**Title:** Forgot Password — invalid email format submission
**Type:** Negative
**Priority:** Medium
**Risk Tags:** `[VALIDATION]`
**AC Ref:** AC-006

**Preconditions:**
- User is on the Forgot Password page.

**Steps:**
1. Enter a malformed email address (e.g., `notanemail`).
2. Click **Submit**.

**Expected Result:**
- Form is not submitted.
- Inline validation error shown for invalid email format.

---

## 8. Session Management

---

### TC-LOGIN-032
**Title:** Session is created on successful login
**Type:** Positive
**Priority:** High
**Risk Tags:** `[REGRESSION]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-001

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Log in with valid credentials.
2. Open browser developer tools → Application → Cookies.
3. Inspect cookies for the application domain.

**Expected Result:**
- A session token/cookie is created upon successful login.
- The cookie has appropriate security flags (`HttpOnly`, `Secure`, `SameSite`).

---

### TC-LOGIN-033
**Title:** Session is invalidated on explicit logout
**Type:** Positive
**Priority:** Critical
**Risk Tags:** `[REGRESSION]` `[STATE-MANAGEMENT]` `[SECURITY]`
**AC Ref:** AC-001, AC-008

**Preconditions:**
- User is logged in and on the dashboard.

**Steps:**
1. Click the **Logout** button / link.
2. Attempt to navigate directly to a protected page URL.

**Expected Result:**
- Session is destroyed on the server side.
- User is redirected to the Login page.
- The protected page is not accessible.

---

### TC-LOGIN-034
**Title:** Session token cannot be accessed via JavaScript (HttpOnly flag)
**Type:** Edge
**Priority:** High
**Risk Tags:** `[SECURITY]` `[EDGE]`
**AC Ref:** AC-001

**Preconditions:**
- User is logged in.
- Browser console is accessible.

**Steps:**
1. Open the browser console.
2. Execute `document.cookie` and inspect the output.

**Expected Result:**
- The session token is **not** visible via `document.cookie`.
- This confirms the `HttpOnly` flag is set on the session cookie.

---

### TC-LOGIN-035
**Title:** Cached page is not accessible after logout
**Type:** Edge
**Priority:** High
**Risk Tags:** `[SECURITY]` `[EDGE]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-001, AC-009

**Preconditions:**
- User has been logged in and has visited the dashboard.
- User has now logged out.

**Steps:**
1. After logout, press the browser's **Back** button to navigate to the dashboard.
2. Observe the page rendered.

**Expected Result:**
- The browser does not render a cached authenticated page.
- User is redirected to the Login page, OR a stale-page message is shown.
- No authenticated content is accessible post-logout via browser back navigation.

---

## 9. Protected Route Access — Authenticated User

---

### TC-LOGIN-036
**Title:** Authenticated user can access a protected page directly via URL
**Type:** Positive
**Priority:** Critical
**Risk Tags:** `[REGRESSION]` `[ACCESS-CONTROL]`
**AC Ref:** AC-008

**Preconditions:**
- User is authenticated (logged in, session active).

**Steps:**
1. Copy the direct URL of a protected page (e.g., `/dashboard`, `/settings`).
2. Navigate to that URL directly in the browser address bar.

**Expected Result:**
- The protected page loads successfully.
- User is not redirected to the Login page.

---

### TC-LOGIN-037
**Title:** Authenticated user navigating between multiple protected pages
**Type:** Positive
**Priority:** High
**Risk Tags:** `[REGRESSION]` `[STATE-MANAGEMENT]`
**AC Ref:** AC-008

**Preconditions:**
- User is authenticated.

**Steps:**
1. From the dashboard, navigate to another protected page (e.g., profile, settings).
2. Navigate back to the dashboard.
3. Navigate to a third protected page.

**Expected Result:**
- All pages are accessible without re-authentication prompts.
- Session remains active throughout navigation.

---

## 10. Protected Route Access — Unauthenticated User

---

### TC-LOGIN-038
**Title:** Unauthenticated user is redirected to Login when accessing a protected page directly
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[ACCESS-CONTROL]` `[REGRESSION]`
**AC Ref:** AC-009

**Preconditions:**
- User is **not** logged in (no active session).

**Steps:**
1. Attempt to navigate directly to a protected page URL (e.g., `/dashboard`).

**Expected Result:**
- User is redirected to the Login page.
- The protected page content is not displayed.

---

### TC-LOGIN-039
**Title:** Unauthenticated user is redirected to Login from all protected routes
**Type:** Negative
**Priority:** High
**Risk Tags:** `[ACCESS-CONTROL]` `[REGRESSION]`
**AC Ref:** AC-009

**Preconditions:**
- User is **not** logged in.

**Steps:**
1. Attempt to access each known protected route directly (e.g., `/dashboard`, `/settings`, `/profile`).

**Expected Result:**
- Every protected route redirects to the Login page.
- No protected page content is visible without authentication.

---

### TC-LOGIN-040
**Title:** After successful login, user is redirected to originally requested protected page
**Type:** Positive
**Priority:** Medium
**Risk Tags:** `[NAVIGATION]` `[UX]`
**AC Ref:** AC-001, AC-009

**Preconditions:**
- User is not logged in.

**Steps:**
1. Attempt to access a protected page directly (e.g., `/settings`).
2. User is redirected to the Login page.
3. Log in with valid credentials.

**Expected Result:**
- After successful login, user is redirected to `/settings` (the originally requested page), not the default dashboard.

> **Note:** If post-login redirect to the originally requested URL is not implemented, this should be raised as a UX gap.

---

## 11. Error Message Security — No User Enumeration

---

### TC-LOGIN-041
**Title:** Login error messages are identical regardless of whether the email exists
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[SECURITY]` `[HIGH-RISK]`
**AC Ref:** AC-002

**Preconditions:**
- A registered user email is known.
- The application is accessible.

**Steps:**
1. Attempt login with a **registered** email + wrong password. Record the exact error message text, colour, and position.
2. Attempt login with an **unregistered** email + any password. Record the exact error message.

**Expected Result:**
- The error message text, formatting, and UI presentation are **byte-for-byte identical** in both cases.
- No timing difference in response that could leak account existence (see also AQ-03).

---

### TC-LOGIN-042
**Title:** Forgot Password response does not reveal whether an email is registered
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[SECURITY]` `[HIGH-RISK]`
**AC Ref:** AC-006

**Preconditions:**
- User is on the Forgot Password page.

**Steps:**
1. Submit the Forgot Password form with a **registered** email. Record the response message.
2. Submit the form again with an **unregistered** email. Record the response message.

**Expected Result:**
- Both responses show the identical message (e.g., "If this account exists, a reset link has been sent").
- The system does not differentiate between registered and unregistered emails in the response.

---

### TC-LOGIN-043
**Title:** Response time is consistent between valid and invalid credential attempts
**Type:** Edge
**Priority:** High
**Risk Tags:** `[SECURITY]` `[EDGE]`
**AC Ref:** AC-002

**Preconditions:**
- A registered user email is known.

**Steps:**
1. Measure the response time of a login attempt with a known-registered email + wrong password.
2. Measure the response time of a login attempt with an unregistered email + any password.

**Expected Result:**
- Response times are consistent (within acceptable variance).
- No noticeable timing difference that could be exploited for user enumeration via a timing side-channel attack.

---

## 12. Standard Login via Phone Number + Password

> **Note — v2 Addition:** Phone number login was identified from the JIRA SPEC-1 description ("email/username/phone number & password") and was absent from v1. TC-LOGIN-044 to TC-LOGIN-048 are partially blocked pending AQ-14 and AQ-15 resolution.

---

### TC-LOGIN-044
**Title:** Successful login with valid registered phone number and valid password
**Type:** Positive
**Priority:** Critical
**Risk Tags:** `[REGRESSION]`
**AC Ref:** AC-001

**Preconditions:**
- A registered, active user account exists with a known phone number and password.
- User is on the Login page.

> **Flag — AQ-14:** Accepted phone number format (E.164 international, national, with/without country code) is undefined. Confirm format requirements with the team before execution.

**Steps:**
1. Enter a valid registered phone number in the email/username/phone field.
2. Enter the correct password in the password field.
3. Click the **Login** button.

**Expected Result:**
- User is authenticated and redirected to the authenticated dashboard.
- No error messages are displayed.

---

### TC-LOGIN-045
**Title:** Login rejected with valid registered phone number and incorrect password
**Type:** Negative
**Priority:** Critical
**Risk Tags:** `[REGRESSION]` `[SECURITY]`
**AC Ref:** AC-002

**Preconditions:**
- A registered, active user account with a known phone number exists.
- User is on the Login page.

**Steps:**
1. Enter a valid registered phone number in the login field.
2. Enter an **incorrect** password in the password field.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- Generic error message is displayed (must not reveal that the phone number is registered or which field is incorrect).
- User remains on the Login page.

---

### TC-LOGIN-046
**Title:** Login attempted with unregistered phone number
**Type:** Negative
**Priority:** High
**Risk Tags:** `[SECURITY]`
**AC Ref:** AC-002

**Preconditions:**
- User is on the Login page.

**Steps:**
1. Enter a phone number that does not exist in the system.
2. Enter any password.
3. Click the **Login** button.

**Expected Result:**
- Login is denied.
- Error message is **identical** to TC-LOGIN-045 in wording and presentation (generic — must not reveal that the phone number is unregistered).

---

### TC-LOGIN-047
**Title:** Login field handles invalid phone number format gracefully
**Type:** Negative
**Priority:** Medium
**Risk Tags:** `[VALIDATION]`
**AC Ref:** AC-003

**Preconditions:**
- User is on the Login page.

> **Flag — AQ-14:** Accepted phone number format is undefined. Parameterise this test once format requirements are confirmed.

**Steps:**
1. Enter a malformed phone number string (e.g., `12345`, `+00-abc-xyz`, `phone123`) in the login identifier field.
2. Enter any value in the password field.
3. Click the **Login** button.

**Expected Result:**
- If the field performs phone-specific format validation: inline validation error is shown before submission.
- If the field accepts any non-empty string as a potential identifier: login proceeds and returns a standard invalid-credential error.
- No application error, stack trace, or crash occurs in either case.

---

### TC-LOGIN-048
**Title:** All three login identifiers (email, username, phone number) work for the same account `[BLOCKED — AQ-14, AQ-07]`
**Type:** Edge
**Priority:** Medium
**Risk Tags:** `[REGRESSION]` `[EDGE]`
**AC Ref:** AC-001

**Preconditions:**
- The same user account is accessible by its registered email address, registered username, and registered phone number.
- User is on the Login page.

**Steps:**
1. Log in successfully using the registered email address (ref TC-LOGIN-001). Log out.
2. Log in using the registered username for the same account (ref TC-LOGIN-004). Log out.
3. Log in using the registered phone number for the same account (ref TC-LOGIN-044). Log out.

**Expected Result:**
- All three login attempts succeed and redirect to the authenticated dashboard.
- All three identifiers are treated as valid entry points for the same account.

> **Flag — AQ-14 / AQ-07:** This test is **BLOCKED** until confirmed: (1) phone number format is defined, (2) all three identifiers are independently supported in the same input field, and (3) all three are guaranteed unique per user.

---

## Ambiguity Log

The following items require clarification before full test execution. Mark affected test cases as **BLOCKED** until resolved.

| ID    | Description | Affected TCs | Severity |
|-------|-------------|--------------|----------|
| AQ-01 | All Acceptance Criteria (AC-001–AC-009) are analyst-inferred. No formal AC exists on the JIRA ticket. Confirm with the Product Owner before finalising test scope. | All | High |
| AQ-03 | **Account lockout policy is completely absent.** No specification for how many failed attempts trigger a lockout, CAPTCHA, or rate-limiting. This is a critical security gap. The application may be vulnerable to brute-force attacks. | TC-LOGIN-017 | Critical |
| AQ-04 | **Password policy is not specified.** Minimum/maximum length, character requirements, complexity rules, and whether common passwords are blocked are all undefined. TC-LOGIN-012 and TC-LOGIN-013 are blocked without knowing field length limits. | TC-LOGIN-012, TC-LOGIN-013 | High |
| AQ-05 | **"Remember Me" session duration is not defined.** The maximum persistence period (hours/days) and behaviour after the defined period are unknown. TC-LOGIN-019 cannot be completed without this. | TC-LOGIN-019, TC-LOGIN-021 | High |
| AQ-07 | **Login identifier ambiguity (Updated v2)** — the JIRA ticket (SPEC-1) explicitly lists "email/username/phone number" as login identifiers. It is unconfirmed whether all three are independently supported in the same field and guaranteed unique per user. Previously flagged for email vs username only; now escalated to include phone number. | TC-LOGIN-007, TC-LOGIN-044, TC-LOGIN-045, TC-LOGIN-046, TC-LOGIN-048 | High |
| AQ-10 | **Behaviour for disabled or deactivated accounts is not described.** It is unknown whether a deactivated account receives a specific error or the same generic invalid-credential message. | Not yet covered — new TCs needed once clarified | High |
| AQ-EXTRA-1 | **Forgot Password reset link expiry and single-use enforcement are not specified.** Duration of link validity and whether links are invalidated after first use are undefined. | TC-LOGIN-029 | High |
| AQ-EXTRA-2 | **Post-login redirect behaviour is not specified.** Whether the app redirects to the originally requested protected page after login is not described. | TC-LOGIN-040 | Low |
| AQ-14 | **Phone number login format not defined.** The JIRA ticket lists phone number as a login identifier but provides no specification on accepted format (E.164 international, national, country code handling, separators). TC-LOGIN-044 to TC-LOGIN-048 are partially blocked until resolved. *(Added v2)* | TC-LOGIN-044, TC-LOGIN-045, TC-LOGIN-046, TC-LOGIN-047, TC-LOGIN-048 | High |
| AQ-15 | **Phone number as unique identifier not confirmed.** Whether a phone number is a verified, unique key per user — and whether SMS/OTP confirmation is required before it can be used as a login credential — is not specified. *(Added v2)* | TC-LOGIN-044, TC-LOGIN-046, TC-LOGIN-048 | High |

---

## Coverage Matrix

| AC ID | Criterion Summary | Covered By |
|-------|-------------------|------------|
| AC-001 | Valid credentials → redirect to dashboard | TC-LOGIN-001, TC-LOGIN-004, TC-LOGIN-032, TC-LOGIN-033, TC-LOGIN-034, TC-LOGIN-035, TC-LOGIN-036, TC-LOGIN-044, TC-LOGIN-048 |
| AC-002 | Invalid credentials → clear error, login denied | TC-LOGIN-002, TC-LOGIN-003, TC-LOGIN-005, TC-LOGIN-006, TC-LOGIN-015, TC-LOGIN-016, TC-LOGIN-017, TC-LOGIN-028, TC-LOGIN-041, TC-LOGIN-043, TC-LOGIN-045, TC-LOGIN-046 |
| AC-003 | Empty required field → inline validation error | TC-LOGIN-008, TC-LOGIN-009, TC-LOGIN-010, TC-LOGIN-011, TC-LOGIN-012, TC-LOGIN-013, TC-LOGIN-014, TC-LOGIN-047 |
| AC-004 | "Remember Me" selected → session persists after browser close | TC-LOGIN-018, TC-LOGIN-019, TC-LOGIN-021 |
| AC-005 | "Remember Me" NOT selected → session ends on browser close | TC-LOGIN-020, TC-LOGIN-022, TC-LOGIN-023 |
| AC-006 | "Forgot Password" → reset link delivered via email | TC-LOGIN-024, TC-LOGIN-025, TC-LOGIN-026, TC-LOGIN-030, TC-LOGIN-031, TC-LOGIN-042 |
| AC-007 | Using reset link → user can log in with new password | TC-LOGIN-027, TC-LOGIN-028, TC-LOGIN-029 |
| AC-008 | Authenticated user → access to protected pages granted | TC-LOGIN-033, TC-LOGIN-036, TC-LOGIN-037 |
| AC-009 | Unauthenticated user → redirected to login page | TC-LOGIN-038, TC-LOGIN-039, TC-LOGIN-040 |

---

*Total scenarios: 48 | Positive: 16 | Negative: 19 | Edge: 13*
*v1 generated by QA Scenario Designer Agent — 2026-04-05 | v2 updated by QA Test Case Updater Agent — 2026-04-05*
