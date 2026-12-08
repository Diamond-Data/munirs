# Munir's reservation widget — how to update it

This folder holds the branded "Reserve a Table" box for the Munir's website. It wraps the
SeatNinja **Book a Table** and **Join Wait List** buttons in Munir's colours and fonts.

There are only two files that matter:

| File | What it is |
| --- | --- |
| `munirs-seatninja-widget.css` | The styling (olive, cream, gold, fonts, button shapes). |
| `munirs-seatninja-widget.html` | A demo page showing the widget three ways, plus an **Install** box with the exact code to paste into the website. |

Open `munirs-seatninja-widget.html` in any browser to see what the widget looks like right now.

---

## How the widget gets onto the website

1. Upload `munirs-seatninja-widget.css` to the website and link it once, inside `<head>`:
   ```html
   <link rel="stylesheet" href="munirs-seatninja-widget.css">
   ```
2. Copy the block of code from the **Install** box at the bottom of the demo page and paste it
   wherever the reservation box should appear.

That is the whole install. Everything else on this page is about changing it later.

---

## Asking Claude to make changes

The easiest way to change the widget is to give Claude both files and tell it what you want in
plain English. Below are ready-to-paste requests for the changes that come up most.

**Before you start, every time:**

1. Open Claude (claude.ai or the Claude app).
2. Attach **both** files: `munirs-seatninja-widget.css` and `munirs-seatninja-widget.html`.
3. Paste one of the requests below. Adjust the wording in *italics* to what you actually need.
4. Download the updated files Claude gives back, open the HTML in a browser to check it, then
   upload them to the website in place of the old ones.

### Put the widget on the website for the first time

> Attached are the CSS and HTML for our reservation widget. Our website is built with
> *[Squarespace / Wix / WordPress / plain HTML — say which]*. Walk me through, step by step,
> where to upload the CSS file and where to paste the widget code so the "Reserve a Table" box
> appears on our *[Reservations / Home]* page. Don't change anything inside the files.

### Change the New Year's Eve notice wording

> In both attached files, change the New Year's Eve notice text to:
> *"For 2026 New Year's Eve reservations, please call Munirs at (518) 631-2892"*
> Change it everywhere it appears (the cream card, the olive card, and the Install box). Keep
> the phone number as a tap-to-call link. Give me back both files.

### Take the New Year's Eve notice down (after the holiday)

> In the attached HTML, remove the New Year's Eve notice paragraph everywhere it appears: the
> cream card, the olive card, and the Install box. Leave the two buttons in place with nothing
> between them. Leave the CSS file alone. Give me back the updated HTML.

### Put up a different seasonal notice (Valentine's, Mother's Day, a private event)

> In the attached HTML, replace the New Year's Eve notice text with:
> *"For Valentine's Day reservations, please call us at (518) 631-2892"*
> Make the same change in all three places (cream card, olive card, Install box). Keep the
> phone number as a tap-to-call link. Give me back the HTML.

### Change the phone number

> In the attached HTML, change the phone number in the notice from (518) 631-2892 to
> *(518) 000-0000* everywhere it appears. Update both the visible number and the tel: link so
> tapping it dials the new number. Give me back the HTML.

### Update the SeatNinja API key

SeatNinja gives you a new key when the old one is rotated. It is the long string of letters and
numbers after `data-api-key=` in the HTML.

> In the attached HTML, replace every SeatNinja `data-api-key` value with this new key:
> *PASTE-NEW-KEY-HERE*
> It appears several times in the file; change all of them and nothing else. Give me back the HTML.

### Change the button labels, tagline, or address

> In the attached HTML, change the *"Join us for small plates & stiff drinks."* line to
> *"[new tagline]"*, and change the address line to *"[new address]"*. Make the change in every
> card that shows it. Give me back the HTML.

### Switch to the dark olive version

> I want the website to use the olive (dark) version of the card instead of the cream one.
> Update the Install box in the attached HTML so the code it shows uses the olive variant.
> Explain what I need to change in the code already on the website.

---

## Rules to give Claude if it gets creative

Paste these along with any request above if the result comes back changed in ways you did not
ask for:

> - Change only what I asked for. Keep every class name, the SeatNinja script address, and the
>   restaurant ID (80094) exactly as they are.
> - The widget appears three times in the HTML (cream card, olive card, Install box). Any change
>   to the widget must be made in all three so they stay identical.
> - Keep the colours and fonts from the CSS. Don't add new styling inline in the HTML.
> - Give me back complete files, not snippets.

---

## Checking that it worked

- Open the updated `munirs-seatninja-widget.html` in a browser. The notice (or its absence)
  should look the same in the cream card and the olive card.
- The notice sits **between** the Book a Table and Join Wait List buttons, not above or below them.
- Tap the phone number on a phone. It should open the dialler with the right number.
- After uploading to the live site, load the Reservations page on a phone and on a computer.

## When something is off

Attach both files and a screenshot of what you are seeing, and describe it in a sentence:

> Here are our widget files and a screenshot. The *[notice is missing / buttons are stacked /
> colours look wrong]* on our live site. Find the cause and fix it, changing as little as possible.
