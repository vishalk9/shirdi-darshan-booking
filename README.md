# Shirdi Sai Darshan Booking – Claude Skill

A [Claude](https://claude.ai) skill that walks you through booking **paid Darshan** at Shri Saibaba Sansthan Trust, Shirdi on the official portal [online.sai.org.in](https://online.sai.org.in/#/paidDarshanAvailability). It works in English, Hindi and other Indian languages.

Claude opens the site in your browser, checks which dates are available, fills in the form with you and explains errors. **You** enter the OTP, the captcha and the payment.

> Not affiliated with Shri Saibaba Sansthan Trust. The Sansthan doesn't authorize booking agents, and this isn't one. It's a helper for devotees booking for themselves and their family.

## What you need
- Claude with the **Claude in Chrome** extension (or another browser Claude can control)
- An Indian mobile number for OTP login (or an email account on the portal)
- Name, age, gender and photo ID (Aadhaar / PAN / Voter ID / Passport / DL / Ration Card) for each devotee. Maximum 4 per booking.

## Install
1. Download the [`skills/shirdi-darshan-booking`](skills/shirdi-darshan-booking) folder, or zip it.
2. Upload the zip as a skill in Claude's settings (where your organization or plan allows custom skills). For Claude Code, copy the folder into `~/.claude/skills/`.
3. Say: *"Book Shirdi darshan for 2 people on 20 Jan"* or *"Shirdi darshan book karna hai"*.

## Doing it by hand (no Claude needed)
1. Open https://online.sai.org.in/#/paidDarshanAvailability and pick a **green** date. Green = available, red = full, blue = not released yet (quota opens about 60 days ahead).
2. Click **Login**, then enter your mobile number, tap **Get OTP**, and fill in the OTP and captcha.
3. Choose the **Slot**, then set the **Male / Female** counts (max 4).
4. **Primary devotee** = the logged-in account (filled in from your profile). Add the others as additional devotees, with names exactly as on their ID.
5. Check the total, pay, and save the **acknowledgement**.

### Common error: "Please add female" / "Please add male"
The Male/Female counts must match **everyone's** gender, including the primary devotee. If the logged-in person is a woman, Female must be at least 1.

### At Shirdi
Carry the acknowledgement and the **same original photo ID** used in the booking for every devotee, and report at the time printed on it. No refunds, no rescheduling.

## Privacy
The skill never stores ID numbers, OTPs or payment details. Never share an OTP or card details with anyone who calls claiming to be from the Sansthan.

## Contributing
The portal changes from time to time. If a step breaks, open an issue or PR with a screenshot.
