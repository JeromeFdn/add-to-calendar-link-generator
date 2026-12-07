# Add to Calendar Link Generator

A single HTML file that turns one event into links people can click to add it to their
own calendar. Covers Google Calendar, Outlook and Microsoft 365, Yahoo, and a
downloadable .ics file for Apple Calendar and Outlook desktop. It also produces a small
block of HTML you can paste into Mailchimp or the Drupal site.

Everything runs in the browser. No account, no server, no third party sees the event
details. The details only travel when someone clicks one of the calendar links, at which
point they go to Google, Microsoft or Yahoo, the same as any other add-to-calendar link.

## Hosting and opening it

Repository: [JeromeFdn/add-to-calendar-link-generator](https://github.com/JeromeFdn/add-to-calendar-link-generator)

Published through GitHub Pages at
<https://jeromefdn.github.io/add-to-calendar-link-generator/>. Commit `index.html` to the
default branch, set Pages to deploy from that branch's root in the repository settings,
and the tool is live. Staff bookmark that URL; there is nothing to install and nothing to
update on anyone's machine. Pushing a change to `index.html` updates it for everyone
within a minute or two.

The page is public at that address, the same as any Pages site, and Pages requires the
repository itself to be public on a free plan. That is fine here, since the tool holds no
Jerome data and no credentials, but it does mean the repository and its commit history are
worth keeping clean of anything that should not be read.

Nothing is saved between visits. Close the tab and the form is empty again.

## Using it

Fill in the event name and start date at minimum. The preview box updates as you type,
and the links underneath are live once the preview shows something.

A few things that are not obvious from the form:

**Time zone.** Enter the time as people in that zone would say it. If a webinar starts at
10 a.m. Central, pick Central and type 10:00. Daylight saving is handled, including the
switchover weekends, so the link lands on the right hour for someone opening it from
another zone.

**Quick duration.** Picking a duration fills in the end time for you. Typing an end time
by hand clears the duration dropdown, so whichever you touched last is what counts.

**Notes.** This becomes the event description in the person's calendar. Plain text only.
Calendar apps handle formatting inconsistently and some strip it entirely.

**Event URL.** Optional, and appended to the end of the notes. Useful for the program
page or the registration form.

## The .ics file, and why it needs a home

Apple Calendar has no add-by-link equivalent, so the .ics file covers everyone the three
web links miss. The file has to exist somewhere before anyone can click through to it.
Two ways to handle that:

Attach it directly to the message. Simplest for a one-off email, and it works in every
client.

Upload it to the website and link to it. Better for a newsletter or a web page, since the
same file serves everyone. Once it is uploaded, paste its address into the HTML snippet
where it says `ICS_FILE_URL`.

If you skip the .ics entirely, the Google and Outlook links still cover most people. Mac
and iPhone users who keep their calendar in Google or Outlook will be fine, because the
link opens their calendar account rather than the Apple app.

## The HTML snippet

Built for Mailchimp's code block and for the Drupal site. The link colors are Jerome teal
(#007c89) so it sits alongside the rest of the template without editing.

The font stack in the snippet lists Figtree first and Arial second. Most email clients,
Outlook desktop included, ignore webfonts, so recipients will see Arial. That is expected
and not worth fighting; it does mean the email will not match this tool's own typeface.

## Accessibility

Every field has a real label. The preview and the status line announce themselves to
screen readers as they change. Focus outlines are Jerome crimson against the teal, which
keeps them visible for keyboard users. The whole form can be completed without a mouse.

Crimson is used only for focus and for errors, so it keeps its meaning. Avoid adding it
as decoration elsewhere in the file.

## Editing it

Everything lives in `index.html`. The styles are at the top, the logic at the bottom. Edit
it, commit, and Pages redeploys on its own.

**Adding a time zone.** Find the `<select id="tz">` block and add an option whose value is
an IANA zone name, for example `America/Anchorage`. Nothing else needs changing; the
conversion code reads whatever is selected.

**Changing the colors.** The palette is in the `:root` block at the top of the stylesheet.
Teal #007c89, crimson #ea0546 and blue #2baadf are the Jerome brand colors. Changing
`--teal` recolors the buttons, rules and link borders together.

**The brand bar.** The three-color stripe under the header is the `.brandbar` element.
Delete it from the markup if you want something plainer.

## Known limits

No recurring events. Adding them would mean building an RRULE editor, which is a
noticeably busier form for something that comes up rarely. If a recurring series is ever
needed, the better path is to build it in a calendar and share that calendar.

No attendee invitations. These links let a person add the event to their own calendar.
They do not send an invite or track who responded. If you need RSVPs, that is Zoom
registration or a form, not this tool.

No saved drafts. Each session starts fresh.
