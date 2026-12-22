# LinkedIn improvement #1: a faster, clearer post composer

**Author:** Ashutosh Singh · **Status:** Draft 1, 23 December 2026 · **Prototype:** `prototype.html`

This is an independent concept written from outside LinkedIn. It uses no internal data. Assumptions are marked, and anything only LinkedIn can answer is listed under Open questions.

## Summary

The new desktop composer puts Schedule and Preview inside a "•••" menu. I propose three changes:

1. Put **Schedule** back beside Post, one click away.
2. Make the main button say **Schedule** once a time is set.
3. Show the **preview beside the editor**, updating as the author types.

## Who this is for

People who write on desktop and plan their posts: creators, founders, recruiters and marketers. They care about when a post goes out and how its first lines look in the feed. People who post occasionally should see no extra complexity.

## Problems

| # | What happens today | Why it matters | Basis |
|---|---|---|---|
| 1 | Schedule takes two clicks: "•••", then "Schedule this post". | It adds a step to every scheduled post and hides the feature from anyone who does not open the menu. | Seen in the composer on 23 December 2026. Buffer's guide describes the earlier flow as [one click on a clock icon](https://buffer.com/resources/how-to-schedule-linkedin-posts/). |
| 2 | With a time set ("Posting at Thu, Dec 24, 6:30 PM"), the main button still says "Post". | The label does not match the result. An author may hesitate, or worry that the post will go live now. | Seen in the composer. The same Buffer guide says the earlier flow ended on a "Schedule" button. |
| 3 | Preview is also inside "•••" and is separate from the editor. | Authors have to move between editing and checking for each change. | Author's experience. Tools such as [Typefully](https://typefully.com/tools/linkedin-post-preview) offer a LinkedIn preview that updates with the draft, which suggests demand but does not measure it. |

I do not know why Schedule was moved. A simpler footer or fewer accidental taps are both reasonable possibilities, so the test below checks that this change does not harm people who post immediately.

## Goals

- Authors can open scheduling in one click.
- The main button always says what it will do.
- Authors can edit and check a post without leaving the editor.

**Not in this version:** the mobile app, best-time suggestions, changes to the scheduled posts list, AI writing tools, and previews for polls, documents or video.

## Requirements

### 1. Schedule in one click (P0)
- A "Schedule" button with a clock icon sits between "•••" and "Post", in the same grey style as "•••".
- It opens the existing date and time picker directly.
- It is disabled when the post is empty, as Post is.
- "•••" stays where it is and keeps "Scheduled posts" and the preview control. The rest of the composer does not change.

### 2. A main button that matches the action (P0)
- No time set: the button says "Post".
- Time set: it says "Schedule", and the separate Schedule button disappears.
- The chosen date, time and time zone stay visible, with Edit and Remove.
- Removing the time returns the button to "Post".

### 3. Side-by-side preview (P1)
- On wide windows, the editor is on the left and the preview on the right.
- The preview updates as the author types and shows attached images.
- Authors can switch between mobile and desktop, and see where "…more" cuts the text.
- Authors can hide the preview. LinkedIn should remember that choice; the prototype does not.
- On narrow windows, Write and Preview become tabs.
- The preview must use the feed's own display rules. A preview that is wrong is worse than none.

### Accessibility
- Every control works by keyboard and has a clear name.
- Focus moves to the main button after a time is chosen.
- The preview does not announce every keystroke to screen readers.

## Edge cases

| Case | Behaviour |
|---|---|
| Time is too soon or too far ahead | Keep the picker open and explain the limit. The prototype uses 10 minutes and three months, as reported by Buffer. |
| The chosen time passes while the author is still editing | Ask for a new time. Never publish immediately without asking. Not built in the prototype. |
| The author changes time zone | Show the zone beside the time before they confirm. |
| Post is too long for the preview | The preview scrolls and the editor stays in place. |

## Order of work

Ship 1 and 2 first. They are small changes to existing controls and fix a step backwards. Ship 3 separately, because it needs more design and engineering work and its effect should be measured on its own.

## Measuring success

LinkedIn would need to supply the current numbers and set targets from them.

| Change | Main measure | Must not get worse |
|---|---|---|
| Schedule button and label | Share of people who open the scheduler and finish scheduling; time from opening the composer to scheduling | Completed immediate posts; posts deleted soon after publishing |
| Side-by-side preview | Share of started posts that get published or scheduled | Composer load time and typing speed; edits made shortly after publishing |

**Test:** run each change as its own A/B test on desktop, and report regular schedulers and occasional posters separately. Before that, ask 5 to 8 desktop authors to schedule a post in both versions and watch where they hesitate.

**Stop or rethink if** immediate posting falls, or if authors press Schedule when they meant Post.

## Risks

- **A busier footer.** Schedule uses a quieter style than Post. If occasional posters are slowed down, show it only to people who have scheduled before.
- **A cramped editor.** The preview can be hidden and becomes a tab on narrow windows.
- **An inaccurate preview.** Share the feed's display code rather than copying its look.

## Open questions for LinkedIn

1. Why did Schedule move into the menu, and did scheduling fall afterwards?
2. What share of desktop posts are scheduled?
3. How many people open Preview, and how often do they return to edit?
4. Is this layout live for everyone or still a test?
