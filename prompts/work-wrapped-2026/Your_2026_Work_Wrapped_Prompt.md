# Your 2026 Work Wrapped: reusable Copilot prompt

Copy everything below the line into Microsoft 365 Copilot. It reads your own calendar, sent email and Teams chats, then builds a Spotify Wrapped-style story in Microsoft colours as an HTML file you can download.

---

Look at my Outlook calendar, my sent emails and my Teams chats from 1 January 2026 to today. Use them to build me a "Your 2026 Work Wrapped" story in the style of Spotify Wrapped, using Microsoft 365 colours and visuals. Give it to me as one downloadable, self-contained .html file.

## 1. Gather and count (use my real data; never make up numbers)

Count a meeting only if all of these are true:
- I accepted it or organised it.
- It had at least one other person in it.
- It was not cancelled, all-day, private, marked as free or out of office.
- It was not a personal block, like lunch, focus time, school pickups, commuting, a hold or travel.

Show all times in my local time zone.

Treat my year like music:
- **Minutes listened:** the total minutes I spent in meetings. Also show the meeting count, total hours, the equivalent in 8-hour workdays, and the average meeting length.
- **Top genre:** what I spent the most time on. Group meetings into genres by keywords in their titles: client or customer time, events and keynotes, learning and office hours, planning and pipeline, team and 1:1s, budget and funding, and other. Show the minutes and share for each.
- **Top artists:** the 5 people I met with most, counted from meetings of 12 or fewer people and leaving out distribution lists. Show meeting count and hours together for each.
- **Top tracks:** my 5 longest meetings, one per title. Show the title, date, length and attendee count.
- **On repeat:** my most repeated meeting. Show how many times it ran and the total minutes.
- **Skipped track:** a recurring status or sync meeting that could have been an email. Show how many times it ran and the total time, plus a light-hearted one-line reason.
- **Busiest day:** the weekday with the most meeting minutes, plus my single busiest date (meeting count and minutes).
- **Emails sent:** the total I sent this year, a count for each month, and my peak month.
- **Teams:** how many Teams chats had activity this year. If you can't see all of them, show it as a minimum, for example "1,000+".
- **Your work anthem:** a funny made-up song title, artist (featuring my top artist) and album name that sum up my year, based on my real patterns.

If any number can't be retrieved, leave that slide out or label it clearly. Don't guess.

## 2. Design: Microsoft 365 meets Spotify Wrapped

**Format**
- A full-screen story of 11 slides that move on by themselves, with progress bars across the top, like Instagram or Spotify Wrapped.
- Header: the four-square Microsoft logo, then "Microsoft 365 | Work Wrapped". The browser tab title is "Your 2026 Work Wrapped".

**Colours**
- Main colours: Microsoft Red #F25022, Green #7FBA00, Blue #00A4EF and Yellow #FFB900.
- Supporting colours: Teams purple #5B5FC7, Fluent blue #0F6CBD, and Copilot gradients from blue #0078D4 to magenta #C03BC4.
- Background: dark navy #0b0d1a with soft, blurred, slowly drifting colour shapes and a light grain texture.

**Look**
- Font: Segoe UI Variable or Segoe UI.
- Cards: frosted glass (Fluent acrylic) with fine borders.
- Icons: simple Teams, Outlook, Calendar and Copilot app icons drawn in code.
- Music touches: a vinyl record, play, previous and next buttons, moving sound-wave bars, and a "Now playing" bar at the bottom showing each slide's track name.

**Slides**
1. **Intro:** the four Microsoft logo squares fly in from the corners and snap together, with Windows-style loading dots running underneath. Headline: "Your year in Microsoft 365."
2. **Minutes listened:** a big number counts up beside a calendar grid that fills square by square in the four logo colours.
3. **Top genre:** a ring chart draws in, one section per genre, with a legend.
4. **Top artists:** a Teams-style roster with a red "LIVE" badge, avatars with initials and green online dots. The #1 avatar pulses like they're speaking, and a "[name] is typing…" bubble appears.
5. **Top tracks:** Teams meeting cards in different colours, each with a bar that grows to show the meeting's length.
6. **On repeat:** a spinning recurring-meeting icon, with dots popping in one for each time the meeting ran.
7. **Skipped track:** a Windows-style Outlook notification slides in saying "This meeting could've been an email", then a red "COULD'VE BEEN AN EMAIL" stamp slams down.
8. **Busiest day:** an Outlook-style Monday to Friday week view where meetings drop into each day, with the busiest day highlighted.
9. **Emails sent:** Outlook envelopes float up the screen while the total counts up and monthly bars grow, with the peak month highlighted.
10. **Work anthem:** an album cover with swirling Copilot colours and a "PARENTAL ADVISORY: BACK-TO-BACKS" label. A record with the Microsoft logo slides out and spins. Show the song title in a shimmering gradient, the artist, the album, a progress bar, play controls, and a "Title by Copilot, based on your year" tag.
11. **Summary:** headline "Your 2026 Work Wrapped". Show every stat as a frosted tile, a "Replay my Wrapped" button, and a small note explaining how things were counted.

**Animation**
- Smooth transitions between slides: fade, blur and scale.
- Items enter one after another: slide up, pop and fade out of blur.
- Numbers count up, and charts and bars grow into place.
- If the viewer's device is set to reduce motion, switch the animations off.

**Controls**
- Tap the right side to go forward and the left side to go back, or swipe.
- Hold to pause, or use the pause button. The arrow keys and spacebar also work.
- Pause automatically when the tab is hidden.

**Phones and computers**
- On a phone: fill the screen in one column, allowing for the notch and home bar.
- On a laptop or monitor: show a large rounded panel with text on one side and visuals on the other.
- Text and charts resize with the screen, and summary tiles go from 2 to 4 per row on wider screens.

**File**
- Everything in one .html file, with all styles, icons and code included and no outside images, fonts or links. It must work offline.
- Put every real number directly into the slides.
- Save it as "Your_2026_Work_Wrapped.html".
