# RunPod referral code: how much credit you actually get ($5–$500, mostly $5), how to claim it, and whether the $10 top-up is worth it

A RunPod referral code gets new users a one-time bonus credit of **$5–$500** (a fixed **$5** in Europe), but only if you sign up with Google through the link as a first-time user and load at least **$10** onto the account. RunPod's own program page is blunt about the odds: most people get $5, and about 96% of non-European users get $10 or less. So treat this as a small free top-up, not a jackpot.

RunPod (Runpod) is a cloud GPU platform you can use for inference, training and fine-tuning, billed by the second from prepaid credits. If you were going to spend $10 on GPU time anyway, the bonus is free money on top. Here's exactly what you get, how to claim it without tripping a condition, and what the credit buys.

> **Quick summary**
> - **Reward:** one-time bonus credit, $5–$500 weighted random outside Europe (most get $5; ~96% get $10 or less), fixed $5 in Europe. Platform credit, not cash, expires after 90 days.
> - **Conditions:** sign up via **Google SSO**, brand-new account (any prior account on the same email, even deleted, disqualifies you), first load of at least **$10**.
> - 👉 [Open RunPod sign-up with the referral code applied](https://console.runpod.io/signup?ref=9vs4cwnv) and claim the bonus after your first $10 load.

## What a RunPod referral code is actually worth

The headline range is $5–$500, but it's a weighted random draw, not an even one. RunPod's documentation states that for non-European customers, most referrals receive $5 and about 96% receive $10 or less. European customers get a flat $5 regardless. There's also a cross-region rule: if a European user refers a non-European user (or the other way around), the non-European side gets the random draw and the European side gets the fixed $5.

Three things people commonly get wrong about this bonus:

- **It's credit, not cash.** You can't withdraw it, transfer it, or get it refunded. It pays for Pods, Serverless and storage, nothing else.
- **It expires.** RunPod's referral program page says credits are non-transferable and expire after 90 days, so plan your first workload within that window.
- **The $10 is your own money.** RunPod doesn't waive the first load; the bonus lands only after you've put in at least $10 yourself. If you never intended to spend anything on GPU time, this offer isn't for you.

Budget around $5, treat anything above that as luck, and the offer does what it says.

## How to claim the bonus, step by step

The conditions are strict, and two of them can't be fixed after the fact.

1. **Open the referral link first.** The referral attaches when you arrive at sign-up through the link. Per RunPod's help center (as relayed by third-party checks), the tracking lives in your browser session, so use one browser, don't clear cookies mid-signup, and don't click a different referral link earlier in the same session.
2. **Sign up with Google SSO.** RunPod's docs are explicit: accounts created through any other method are not eligible for the bonus, even if you use the same email later.
3. **Use an email with no RunPod history.** A previous account on that email, including a deleted one, disqualifies you. (Accounts must also have been created after June 15, 2025; anyone signing up today clears that automatically.)
4. **Load at least $10.** The bonus credits are awarded only after this first $10 load clears.

One more thing worth knowing: **there is no way to attach a referral code after you've signed up.** If you create the account first and go looking for a code afterwards, the bonus is gone. And if you're wondering about a box to type a code into at checkout, there isn't one; RunPod has no manual code, the `ref=` link is the whole mechanism.

For developers wiring RunPod into their own app or script, RunPod's docs support one extra parameter: `https://console.runpod.io/signup?ref=9vs4cwnv&skip_onboarding=1` skips the first-time setup survey. It only works on the console domain (not runpod.io), it does nothing for existing accounts, and if you're genuinely new to RunPod the guided setup is worth keeping.

Ready to claim it? 👉 [Start the Google sign-up with the code already attached](https://console.runpod.io/signup?ref=9vs4cwnv) — the bonus appears in your balance after your first $10 load.

## What your bonus credit buys: RunPod pricing

RunPod has no subscription tiers. Everything is prepaid credits, billed per second, with no data transfer fees. The catch is that you pay for storage separately, and the price you see depends on which cloud you pick: Secure Cloud (RunPod-managed data centers, the recommended option for production) or Community Cloud (peer hosts, cheaper, variable reliability, and RunPod has stopped accepting new hosts).

Secure Cloud list prices as of December 2026:

| GPU | VRAM | Secure Cloud list price | What a $5 bonus covers |
| --- | --- | --- | --- |
| RTX 4090 | 24 GB | $0.89/hr | ~5.6 hours |
| RTX 5090 | 32 GB | $1.39/hr | ~3.6 hours |
| H100 PCIe | 80 GB | $2.89/hr | ~1.7 hours |
| Storage | — | $0.20/GB/month | — |

👉 [Open RunPod with the referral code and check current console prices](https://console.runpod.io/signup?ref=9vs4cwnv) — prices shift, so confirm on the billing page before you deploy.

A few billing rules that change the math, all from RunPod's own docs and pricing pages:

- **A stopped pod still bills its disk** at $0.20/GB/month until you terminate it, and network volumes bill until deleted. A 500 GB volume sitting on a stopped pod costs $100/month. Terminate, don't just stop.
- **Deploying a pod requires at least one hour of credit** for that setup, even if you run it for ten minutes. (After that, billing is per second.)
- **Credits are non-refundable and can't be withdrawn**, so load roughly what you'll use.
- **At a $0 balance, pods stop**, and pods without a network volume get terminated along with their data. Low-balance alerts are worth turning on.
- **No free trial exists.** The referral bonus is the only new-user credit on the platform. Founders can apply separately to the Startup Program ($1,000 in credits for startups under $1M funded, $5,000 for VC-backed ones under $5M), but that's an approval process, not an automatic perk.

For a typical first month of experimenting, say 40 GPU hours on an RTX 4090 plus a 100 GB network volume, you'd land around $43. The $10 you load to trigger the bonus covers roughly the first 11 hours of that 4090.

## Is RunPod even the cheapest GPU cloud? Honestly, no

If your only criterion is the lowest hourly rate, RunPod doesn't win. On December 2026 readings, a typical RTX 4090 rented for about **$0.47/hr on Vast.ai** (from $0.43) and about **$0.40/hr on Lium**, against RunPod's $0.89 Secure Cloud list price. On H100 PCIe, Vast's lowest offers were around $1.83–$1.84 vs RunPod's $2.89. RunPod's Community Cloud RTX 4090 was $0.34/hr on a December 9 read, which narrows the gap, but that inventory is shrinking and reliability varies by host.

Where RunPod stands alone is the sign-up reward. Among mainstream GPU clouds, it is the only one whose referral code gives the new user anything. Vast.ai and Lium referral codes give new users no bonus (Lium has a separate conditional $5 sign-up credit, expired after 14 days and subject to a daily budget, and Novita's $10 is LLM API credits through a friend-invite program, not GPU credit). Every other platform's "referral code" pays only the person sharing it.

That shapes who RunPod makes sense for. It's the better pick if you want managed Secure Cloud with predictable reliability, per-second billing for short experiments, Serverless endpoints that scale to zero, or the template ecosystem for one-click fine-tuning setups. If you're running long batch jobs at the absolute lowest cost and don't mind filtering individual hosts, the marketplace-style platforms are cheaper; you just won't get a bonus there either.

## FAQ

**Does everyone get the $500 RunPod bonus?**
No. It's a weighted random draw where most people get $5 and about 96% get $10 or less. Only non-European users are in the draw at all; European users get a fixed $5.

**Can I get the bonus by just signing up without loading money?**
No. The bonus is awarded only after your first load of at least $10, and that $10 is your own prepaid balance, not a waived fee.

**Is there a RunPod promo code or coupon?**
No. RunPod publishes no promo code and has no public coupon; referral links with a `ref=` parameter are the only new-user reward mechanism.

**Does RunPod have a free trial?**
No. RunPod has no free trial of any length; the referral bonus credit is the only free compute a new user can get.

**Can I add a referral code after creating my account?**
No. The code can't be changed or attached retroactively, so the referral link has to be the thing you open before you sign up.

## Who should use this code

The decision rule is simple. If you're going to load $10 of GPU credit anyway, open the referral link first and collect the bonus, worst case it's $5 of free compute, best case more. If you have no intention of spending anything on cloud GPUs, skip it, because the conditions will never trigger. And if rock-bottom hourly cost on long batch jobs is your only priority, cheaper marketplace hosts exist; just know that none of them will give you a sign-up bonus.

One last check before you click: confirm the Google account you'll use has never had a RunPod account, since that's the one condition nobody can undo. 👉 [Claim the RunPod referral bonus here](https://console.runpod.io/signup?ref=9vs4cwnv), sign up with Google, load $10, and the credit is yours.
