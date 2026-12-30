---
title: "You Never Clicked \"Sign in with…\". It Can Still Open Your Account."
date: 2026-12-30T07:11:36Z
description: "Quiet, but strong risk of centralization."
tags: ["centralization", "security", "research"]
draft: false
---

A company you never signed up with can log in to your accounts. Without your password. Without asking you.

It doesn't need to hack anything for this. The website agreed to it when it added one button: "Sign in with Google". Or Apple. Or Microsoft. Or Facebook.

And these buttons are everywhere. In 2023, researchers opened the 1,000 most popular websites by hand. 750 of them had a login, and 351 of those had at least one "Sign in with…" button [[1]](#references). That's **almost half**.

| Login provider | Websites | Share of websites with a login |
| -------------- | -------- | ------------------------------ |
| Google         | 276      | 37%                            |
| Facebook       | 213      | 28%                            |
| Apple          | 155      | 21%                            |
| Twitter (X)    | 51       | 7%                             |
| GitHub         | 27       | 4%                             |
| Microsoft      | 25       | 3%                             |

Three companies are far ahead of everyone else.

This post is not about one bad company. It's about a system where a few companies answer one question for the whole internet: **who are you?**

## You don't own your account

When you click "Sign in with…", the website doesn't check who you are. It asks the login provider, and the provider answers: "Yes, it's them". The website checks that the answer really came from the provider and opens the door.

Read that again. The website checks **the provider**. Not you.

So the real owner of your account is whoever can give that answer. They can:

- **Block you.** A father took photos of his sick son for a doctor. Google's system flagged them as abuse and he lost his email, contacts, photos and phone number. Police found no crime. He still didn't get the account back [[2]](#references).
- **Fail you.** In 2018, Facebook had a security problem and logged out around 90 million people, also from the apps where they used Facebook Login [[3]](#references). In 2020, Google couldn't check its own users for 47 minutes because of one wrong quota [[4]](#references).
- **Become you.** The provider can say "yes, it's them" when it's not you. The website will never see the difference.

I found no evidence that any of these companies has ever done the last one. Laws forbid it. But a law is not a lock. The only thing between them and your account is their decision not to do it.

## I deleted my account at the provider. Am I safe?

No.

You deleted your account **at the provider**. Your accounts on other websites are still there, still waiting for someone to say "yes, it's them".

And "deleted" is a slow word. Google, for example, says it usually takes about 2 months, and backups can live for up to 6 months [[5]](#references).

But let's say everything is really erased. It changes nothing. The provider can create your account again: same email, same everything. Even the internal ID that websites use to recognize you is just a value that the provider gives out. Google, for example, says it never reuses these IDs. That is a promise, not a limitation.

You think nobody would bring dead accounts back? It has already been done, and not even by a provider. A researcher bought the domain of a dead startup, created the employees' emails again and used "Sign in with Google". ChatGPT, Slack, Notion, Zoom and HR systems with social security numbers: everything opened [[6]](#references).

The company was dead. The accounts were not.

## I've never used these buttons. Am I safe?

Also no. And this is the worst part, because you never agreed to anything.

An account at a provider doesn't need the provider's own email. You can create a Google account with any address: `test@random.com` or `342432@sdajkl.com` [[7]](#references). So:

1. You sign up on a website with `test@random.com` and a strong password. No buttons.
2. An account for `test@random.com` appears at some provider. You didn't create it.
3. Someone clicks "Sign in with…". If the website only looks at the email, it opens **your** account.

Your 30-character password? Nobody asked for it.

### But the provider checks the email, right?

Usually, yes. It sends a code to your inbox, and without this code a stranger can't use your address.

Now think about who does this check. **The provider does.** It's a rule in its own code, on its own servers. The website can't see if the code was really sent. It only sees `email_verified: true`.

So for the provider this check doesn't exist. It can create an account for any email in the world, skip the code, write `email_verified: true`, and the website has no way to know it's a lie. Nothing technical is stopping it.

Sounds like a theory? Look what happened when this check broke:

- **Apple, 2020.** A researcher asked Apple's server to confirm any email he wanted. It did, with a real Apple signature. It didn't matter if the victim had an Apple ID or not. Apple paid him $100,000 and found no sign that anyone had used the bug [[8]](#references).
- **Microsoft, 2023.** An attacker could write any email into their own Microsoft account settings, and some websites let them in as that person [[9]](#references).
- **Google, 2024.** Attackers skipped the email check, created accounts with other people's addresses and used them to sign in to other services. One victim's Dropbox appears to have been opened this way [[10]](#references).

Three companies. Three different bugs. The same result: someone else becomes you.

## Can the website protect me?

Almost never.

**If you signed up with the button**, nothing protects you. The provider gives out your ID, and the provider confirms it. Every check ends with a question to the same company.

**If you signed up with a password**, the website could ask for it before letting the button in. But the whole point of the button is to skip the password. So don't count on it.

And if your email is Gmail, Outlook or iCloud, even the password doesn't help. "Forgot password?" sends the reset link to the same company.

## And if hackers get the key?

Everything above was about the providers themselves. But keys can be stolen.

It has already happened. In 2018, hackers stole the login tokens of about 30 million Facebook users. Facebook said other apps were not touched [[11]](#references).

In 2023 it was worse. Hackers got one Microsoft signing key, made in 2016. With it they signed their own "yes, it's them" and walked into the mailboxes of 22 organizations and more than 500 people. The US Secretary of Commerce was one of them. From the State Department alone they took about 60,000 emails [[12]](#references).

The victims' passwords didn't matter. The hackers stayed inside some mailboxes for at least six weeks, and it was the State Department that noticed, not Microsoft. Nobody could even say for sure how the key was stolen.

That key opened only Microsoft's email. Now imagine a key behind one of those "Sign in with…" buttons. It doesn't open accounts one by one. It opens **every door that trusts it, at the same time**. You won't get a warning. You will probably read about it in the news, when it's already over.

## Web 3.0 to the rescue?

In Web 2.0, a few companies hold the keys. Web 3.0 has a better idea: **the key should be yours**.

Take "Sign-In with Ethereum" [[13]](#references). It sounds like one more button from one more company, but it works differently:

1. Your wallet keeps a secret key. Only you have it.
2. The website sends you a message, and you sign it with this key.
3. The website checks **your** signature and lets you in.

There is no step where a company says "yes, it's them". No login company can lock you out, and nobody can sign for you without your key.

But this freedom has a price. There is no "Forgot password?" button and no support to call. Lose the key and its backup, and you **will** lose the account forever. And if you give the key to a company to keep it safe, you are back where you started: someone else can become you.

**Passkeys** take the same idea and make it easier. Your phone or laptop creates a separate key for every website, and you unlock it with your fingerprint or face. The website checks the key directly, without asking a provider [[14]](#references). If one key is lost, your other accounts are safe, and the website can still help you get back in. You don't need crypto for this, and many websites already support it.

They are not perfect. Nowadays passkeys are often synced through your Google or Apple account, so the same companies are close again. But this time they only store your keys. They don't answer for you.

So the question is not "Web 2.0 or Web 3.0?". The question is: **who holds the key?**

## TL;DR

Behind every "Sign in with…" button is a company that can say "yes, it's them" about you. It can open your accounts even after you leave it, and on some websites even if you never joined.

The problem is not one bad company. The problem is **centralization**: one company, one bug or one stolen key can become **anyone**. The way out is to hold your own key, and passkeys are the easiest way to start.

It's not a question of which company you trust. Nobody asked you.

## References

1. L. Jannett et al., [SoK: SSO-Monitor - The Current State and Future Research Directions in Single Sign-On Security Measurements](https://oaklandsok.github.io/papers/jannett2024.pdf), IEEE EuroS&P, 2024. Percentages are my calculation from their numbers.
2. 9to5Google, [Report on a Google account locked over a medical photo](https://9to5google.com/2022/08/22/google-locked-account-medical-photo-story/), 2022. The story was first reported by The New York Times.
3. Facebook, [Security Update](https://about.fb.com/news/2018/09/security-update/), 2018.
4. Google Cloud, [Incident report, December 14, 2020](https://status.cloud.google.com/incident/zall/20013).
5. Google, [How Google retains data we collect](https://policies.google.com/technologies/retention).
6. Truffle Security, [Millions of Accounts Vulnerable due to Google's OAuth Flaw](https://trufflesecurity.com/blog/millions-at-risk-due-to-google-s-oauth-flaw), 2025.
7. Google, [Create a Google Account](https://support.google.com/accounts/answer/27441).
8. B. Jain, [Zero-day in Sign in with Apple](https://bhavukjain.com/blog/2020/05/30/zeroday-signin-with-apple/), 2020.
9. Descope, [nOAuth: How Microsoft OAuth Misconfiguration Can Lead to Full Account Takeover](https://www.descope.com/blog/post/noauth), 2023.
10. Krebs on Security, [Crooks Bypassed Google's Email Verification to Create Workspace Accounts, Access 3rd-Party Services](https://krebsonsecurity.com/2024/07/crooks-bypassed-googles-email-verification-to-create-workspace-accounts-access-3rd-party-services/), 2024.
11. Facebook, [An Update on the Security Issue](https://about.fb.com/news/2018/10/update-on-security-issue/), 2018.
12. Cyber Safety Review Board, [Review of the Summer 2023 Microsoft Exchange Online Intrusion](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf), 2024.
13. W. Chang et al., [ERC-4361: Sign-In with Ethereum](https://eips.ethereum.org/EIPS/eip-4361), 2021.
14. Google, [Passkeys](https://developers.google.com/identity/passkeys).
