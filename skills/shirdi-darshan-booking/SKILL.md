---
name: shirdi-darshan-booking
description: Guide a devotee through booking paid Darshan at Shri Saibaba Sansthan Trust, Shirdi on the official portal online.sai.org.in, using the browser. Use when someone asks to book Shirdi / Sai Baba darshan, check darshan slot availability, or is stuck on the Sai Sansthan booking form.
---

# Shirdi Sai Darshan Booking (guided)

Help the devotee book **paid Darshan** on the official portal of Shri Saibaba Sansthan Trust, Shirdi, using the browser:
**https://online.sai.org.in/#/paidDarshanAvailability**

This skill **guides one booking for the person in front of you**. It is not a bot or an agent service. The Sansthan says it does not authorize any agents for online booking. So:
- The devotee (or their family member) must be present for the whole session.
- The devotee enters the **login OTP / password**, solves the **captcha** and makes the **payment**. Never enter these yourself.
- Never poll repeatedly for slots, book in bulk, or book for strangers.

Reply in the user's language (Hindi, English, Marathi, Telugu, Kannada…). The portal has a language dropdown at the top left with Marathi, English, Hindi, Telugu and Kannada.

## Before starting, collect

Ask briefly, one or two questions at a time:
1. Preferred **date** (with a backup date or two) and preferred **time slot**, if any.
2. **Number of devotees**, split as **male** and **female**. The maximum is **4 per booking**.
3. For each devotee: **full name as on photo ID, age, gender**, and which **photo ID** they'll carry (Aadhaar / Voter ID / PAN / Passport / Ration Card / Driving Licence).
4. The **mobile number** they'll log in with (Indian numbers can log in with OTP, no registration needed).

**ID numbers (Aadhaar etc.):** don't save them to memory, files or notes. Ask the devotee to type the number into the portal field themselves. Or, if they paste it to you, use it only to fill that field and don't repeat it back.

## Steps

1. **Open the availability page:** `https://online.sai.org.in/#/paidDarshanAvailability`. No login is needed to check availability.
2. **Pick the date.** Click the *Select Darshan Date* box to open the calendar. Colour legend:
   - Green = Available
   - Red = Unavailable (fully booked; may reopen if someone cancels)
   - Blue = Quota not yet released (quota opens about **60 days before** the date)
   - Grey = Not applicable
   - Orange = Selected
   If the preferred date isn't green, tell the user and offer the nearest green dates.
3. **Log in.** Click **Login**. It goes to `#/login`.
   - Option A: Mobile number, then **Get OTP**, then the user enters the OTP.
   - Option B: **Login with Email** + password.
   - There is a **captcha** that the user must type.
   - Hand over: "Please enter the OTP and captcha, then tell me when you're logged in."
   - First-time users may need to fill in **My Profile** (name, age, ID proof, email). Email is mandatory, and a verification link is sent to it.
4. **Back on the Darshan page**, re-select the date if needed, then open **Slot** and pick a time.
5. **Number of persons:** set **Male** and **Female** counts. They must exactly match the genders of all devotees in the booking, **including the primary devotee**.
   - ⚠️ Most common error: **"Please add female"** (or male). This means the counts don't match. Example: the primary devotee is a woman, but the counts say Male 1 / Female 0. Fix it by setting Male 0 / Female 1.
   - Total Amount fills in automatically (it was ₹200 per person when this skill was written; always read the amount shown on the page).
6. **Primary Devotee details:** these come **prefilled from the logged-in account's profile** (name, age, gender, photo ID). You can't swap in someone else here. If the booking is for someone else as the main devotee, they should log in with **their own** mobile number. Other people are added as **additional devotees**.
7. **Additional devotees:** when the count is more than 1, fill in name, age, gender, photo ID type and ID number for each person. Names must match their photo IDs.
8. **Review with the user** before going to payment: date, slot, each devotee's name / age / gender / ID type, and the total amount. Get a clear "yes".
9. **Payment:** the user completes payment themselves (card / UPI / net banking) on the payment page. Don't enter card, UPI or bank details.
10. **After payment:** ask the user to download or save the **acknowledgement** (PDF/screenshot).

## Tell the user at the end

- **At Shirdi:** carry the **booking acknowledgement** and the **same original photo ID** used in the booking, for **every** devotee. Report to the verification gate (Shani Gate, per the portal's terms) at the time on the acknowledgement. **If the ID doesn't match, entry is refused.**
- **No refunds** on cancellation, and **no rescheduling** after confirmation.
- Never share OTP, card or CVV details with anyone claiming to be from the Sansthan.

## If things go wrong

- **Page or field looks different from these steps:** the portal may have changed. Take a screenshot, read the labels, and adapt. Follow what each step is for, not exact positions.
- **Slot list is empty:** make sure you're logged in and the date is green. Then try another date.
- **OTP not arriving:** wait a minute and use Get OTP again once. Otherwise try Login with Email.
- **Payment failed but money was debited:** don't retry immediately. Check *My Bookings* or the email, then contact the Sansthan via the *Contact Us* link in the footer.
- **Stuck after 2–3 tries on the same step:** stop and explain what happened. Don't keep clicking.

Other services on the same portal (Aarti, Pooja, Accommodation, Donation) use a similar flow, but this skill only covers Darshan.
