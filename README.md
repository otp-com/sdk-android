# otp.com Android SDK

Verifies a phone number or an email address with a one-time code. The channel is chosen by your
account routing, so you pass the recipient and nothing else.

Requires **Android API 26** (8.0) and Java 17 to build.

API 26 rather than 24, and the reason is the security floor: the SDK proves that a send came from
your app with a hardware-backed Keystore key, and hardware attestation is only guaranteed from 8.0. A
device below it may have no hardware attestation at all and would fall back to a software key whose
signing key sits in the AOSP source, which proves nothing. Advertising a floor that is silently not a
floor on part of the fleet is worse than not supporting that part of the fleet.

## Before you start

You need two keys, and they are not interchangeable.

1. Sign in at [panel.otp.com](https://panel.otp.com?utm_source=github-sdk-android). If you do not
   have an account yet, [create one](https://panel.otp.com/signup?utm_source=github-sdk-android); it
   takes a minute and comes with sandbox credit.
2. Open your app, then **API Keys**, and create two:
   - a **publishable key** (`otp_pk_live_…`) for this SDK, which goes in your app;
   - a **server key** (`otp_live_…`) for your own backend, which never leaves it.
3. While you are integrating, use the `otp_pk_test_…` and `otp_test_…` pair instead. Sandbox sends no
   real messages and costs nothing.

The publishable key is meant to be readable: it ships inside your APK, it is scoped to that one app,
and it can only start and answer verifications. It cannot read a recipient and it cannot exchange a
verification, which is why the server key exists and why it stays on your server.

## Install

```kotlin
dependencies {
    implementation("com.otp:sdk-android:0.4.1")
}
```

Nothing to add to your manifest. The SDK declares the internet permission and its own screen host,
and manifest merging does the rest.

## Use it

Configure once, at launch:

```kotlin
OtpClient.configure(context, "otp_pk_live_…")
```

Then run a verification. This presents a screen, sends the code, takes the user's input, and returns
when it is done:

```kotlin
val verification = OtpClient.verify("+14155552671")
```

If your flow has no phone field yet, let the SDK collect it:

```kotlin
val verification = OtpClient.verify(collecting = RecipientKind.PHONE)   // or EMAIL
```

Both are `suspend` functions, and both throw an `OtpException` of kind `CANCELLED` if the user closes
the screen.

In a Compose app you can place the same screen in your own composition instead, which keeps it inside
your navigation and gives it your own Material theme:

```kotlin
OtpVerification(recipient = "+14155552671") { result ->
    result.onSuccess { verification -> /* verification.token */ }
}
```

The message and the screen both use the locale you pass, by default `Locale.getDefault()`. With
`null`, the screen still follows it and the message uses your app's default. To override it:

```kotlin
val verification = OtpClient.verify("+14155552671", locale = "en-GB")
```

The screen speaks English, Turkish, Russian, Arabic, German and French, plus any language you supply
[texts](#custom-texts) for, lays itself out right to left
where the language reads that way, follows the system light and dark appearance, and takes its accent
colour from your panel.

## Custom texts

Pass `texts` to `configure` to reword or translate the built-in screens. It is a
`Map<String, Map<String, String>>` that maps a language tag to text keys to texts.

```kotlin
OtpClient.configure(
    context,
    publishableKey = "otp_pk_test_…",
    texts = mapOf(
        "en" to mapOf(
            "entry.continue" to "Send my code",
            "code.sentTo" to "Check {1}",
        ),
        "es" to mapOf(
            "code.title" to "Introduce el código",
            "entry.continue" to "Continuar",
        ),
    ),
)
```

- The SDK ships `ar`, `de`, `en`, `fr`, `ru` and `tr`. You can change any text in those, and add a
  language such as `es` by supplying its texts.
- Tags are case-insensitive, `_` and `-` are the same, and the most specific tag wins: on a `pt-BR`
  screen a `pt-BR` entry beats a `pt` one. An `en` entry applies to `en-GB`.
- For each key the screen shows the first of these that exists: your text for its language, the SDK's
  text for that language, your `en` text, the SDK's English.
- Some texts carry a value the screen fills in. Write `{1}` where it goes, or leave it out to omit the
  value. A `%` is shown as written.
- A blank text or an unknown key is ignored. A wrong entry never makes the SDK fail.
- Each `configure` call replaces the earlier texts, and a call without `texts` clears them.
- The screen's language is the `locale` you pass to `verify` and the other calls that take one.
  Without it the screen follows `Locale.getDefault()`: the phone's language, or the per-app language
  if the user set one.
- Right-to-left layout follows the screen's language, including one you supply texts for.

Country names in the dialing code picker come from the operating system and are not part of `texts`.
Buttons have a fixed height, so keep button texts about as long as the defaults. Plural forms are not
supported, which is why the defaults read like "Attempts left: 2".

| Key | Default (English) | `{1}` |
| --- | --- | --- |
| `code.title` | Enter the code | |
| `code.sentTo` | We sent it to {1} | The masked recipient, such as `+14****71` |
| `code.expiresIn` | Expires in {1} | Time left: `1:05` from a minute up, seconds alone below it (`9`) |
| `code.expired` | This code has expired. | |
| `code.resend` | Send a new code | |
| `code.resendIn` | Send a new code in {1} | Seconds until a resend is allowed, as a number |
| `code.wrong` | That code did not match. | |
| `code.wrongWithAttempts` | That code did not match. Attempts left: {1} | Attempts left, as a number |
| `code.noAttemptsLeft` | No attempts left for this code. | |
| `entry.phoneTitle` | Your phone number | |
| `entry.emailTitle` | Your email address | |
| `entry.subtitle` | We will send you a code to confirm it. | |
| `entry.emailPlaceholder` | name@example.com | |
| `entry.continue` | Continue | |
| `country.title` | Country | |
| `country.search` | Country or code | |
| `common.close` | Close | |
| `error.network` | No connection. Check your network and try again. | |
| `error.rateLimited` | Too many attempts. Please wait a moment and try again. | |
| `error.invalidRecipient` | That does not look right. Check it and try again. | |
| `error.unreachable` | We cannot reach you there. Try another number or address. | |
| `error.expired` | This verification has expired. Start again. | |
| `error.generic` | Something went wrong. Please try again. | |
| `whatsapp.open` | Open WhatsApp | |
| `whatsapp.useSms` | Send it by SMS instead | |
| `whatsapp.approveTitle` | Confirm on WhatsApp | |
| `whatsapp.approveSubtitle` | Send the message that opens from {1} and you are done. There is no code to enter. | The masked recipient, such as `+14****71` |
| `whatsapp.waiting` | Waiting for your message… | |
| `code.resendExhausted` | No more codes can be sent for this attempt. | |

## The one thing to get right

**`verification.token` is the result. Nothing else is.**

Send it to your own backend, which exchanges it with your **server** key:

```
POST https://api.otp.com/api/v1/verifications/exchange
Authorization: Bearer otp_live_…

{ "verification_token": "…" }
```

It answers with what was actually verified:

```json
{
  "otp_id": "6f0d2c5e-1c3a-4f1b-9a2e-6a1f2b3c4d5e",
  "recipient": "+14155552671",
  "recipient_type": "phone",
  "channel": "sms",
  "verified_at": "2026-09-08T19:33:21Z"
}
```

Until you make that call, your backend knows nothing. A success read off a device you do not control
is not evidence, and anyone running a modified build can claim any outcome they like. The token is
short-lived and single-purpose, so treat it as the only thing you trust.

Our [backend SDKs](https://github.com/otp-com?utm_source=github-sdk-android) do this call for you in
Node, PHP, Go and Python.

## Resuming

On the WhatsApp channel the code is not sent until the user messages us, which means they leave your
app and Android may kill it while they are away. Call this when your app becomes visible and they
come back to the screen they left:

```kotlin
val verification = OtpClient.resumeInterrupted()
```

It returns null when there was nothing in flight, which includes a verification that expired while
they were away and one they closed without answering. If their WhatsApp message approved the
verification while they were away, it returns the proof directly and shows no screen. In a Compose
app, `OtpResumedVerification` is the same thing as a composable.

## Your own screen

The drop-in screen has no view-slot API, because a screen assembled from someone else's slots is
worse than one you wrote. If you want a different screen, build it on the same core the drop-in uses:

```kotlin
val session = OtpSession()
val pending = session.start("+14155552671")

pending.codeLength         // how many boxes to draw, and it is not always 6
pending.expiresAt          // count down from this
pending.resendAvailableAt  // null means it can never be resent, not "resend now"
pending.handoffUrl         // WhatsApp only: open this
pending.completion         // CODE: the user enters one. INBOUND: their WhatsApp message is the answer

when (val outcome = session.submit(entered)) {
    is CodeSubmission.Verified -> outcome.verification.token
    // A wrong code is an outcome, not an error.
    is CodeSubmission.Rejected -> outcome.attemptsRemaining
}
```

When `completion` is `OtpCompletion.INBOUND` there is no code to collect. Open `handoffUrl` and wait
instead:

```kotlin
val outcome = session.awaitApproval()   // same shape as submit
```

Everything a screen needs is on `PendingOtp`, including both deadlines, so a `CODE` verification is
never polled. An `INBOUND` one is, and `awaitApproval` is that loop: it reads the verification every
few seconds until it is approved, expired or failed. Which WhatsApp mode your account runs is set on
our side; read `completion` rather than assuming one.

Two values are worth reading rather than assuming. `codeLength` is your account's setting and it is
not always six. `resendAvailableAt` being null means this verification can never be resent, which is
the opposite of "resend is available now": show no button at all rather than one that always fails.

After a restart you can pick a verification back up without having stored anything yourself:

```kotlin
val inFlight = OtpClient.interrupted     // reads the device, makes no request
if (inFlight != null) {
    val pending = OtpSession().resume(inFlight.otpId)
}
```

An `INBOUND` verification that was approved while the app was away carries its proof in
`pending.verification` on that first `resume`. The API issues it once, so take it from there rather
than calling `resume` again.

## Device integrity

The SDK registers a hardware-backed Keystore key on first use and signs every send with it, and the
API verifies the attestation chain up to Google's root. That is what stops a publishable key lifted
out of your APK from being used outside your app.

You configure nothing for this. Two consequences worth knowing:

- **An emulator cannot produce a proof.** Its attestation cannot be verified, so where a proof is
  required the send is refused with kind `DEVICE_PROOF_REJECTED`. Test that path on hardware.
- **Whether a proof is required follows the key.** A sandbox key (`otp_pk_test_…`) never requires
  one, so an emulator is fine while you integrate. A live key does, once the platform asks for it,
  which is why the last thing to test before going live is a real device with your live key.

## Errors

Every call throws `OtpException`. Read `kind` to decide what to do, and keep `message` for your logs:
it is written for you, not for your user, and it is not translated.

```kotlin
try {
    val verification = OtpClient.verify(recipient)
} catch (error: OtpException) {
    when (error.kind) {
        OtpException.Kind.CANCELLED -> Unit                       // the user closed the screen
        OtpException.Kind.RATE_LIMITED -> wait(error.retryAfterSeconds)
        OtpException.Kind.VALIDATION_FAILED -> showYourOwnFieldError()
        else -> log(error)
    }
}
```

`error.type` carries the API's own name for the failure, which is what tells two failures of the same
kind apart: a `CONFLICT` is either a recipient no channel can reach or a verification that can never
be resent again.

## Support

Docs and status: [otp.com](https://otp.com?utm_source=github-sdk-android). Anything else:
info@otp.com.
