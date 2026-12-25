# Draw three apps you use

Day 2, challenge 1. About 50 minutes. Nothing is built today. You draw how three apps you use every week are wired, and find the one that is not the shape it looks like.

First exercise, or stuck on how to start? [How to approach exercises in this course?](https://ai-builder-course.com/c/no-code/approach)

## Background and objectives

The three apps are yours to pick: a messaging app, a bank, a map, a streaming service, a shop, a game. They are real apps, so draw only what you can see, and what your browser's tools show you.

You use the four parts of any app (dining room, kitchen, storeroom, suppliers), the waiter called an API, a ticket with five lines, and the seven shapes. `WIRING.md` explains each one. The folder `menu/` holds the ten templates you will start from later. Each one's drawing is a table, in its `WIRING.md`. The folder is read only: ask Claude to read it, never to change it. Your drawings go in `drawings/`, as text drawings in a Markdown file, with the parts in [square brackets].

## Before you start

- Chrome is installed. You open its developer tools with Command, Option and I on a Mac, or F12 or Control, Shift and I on Windows. Then click the Network tab. Try it once on any page.
- Read `WIRING.md`.

## Before you ask Claude

Write these in `ANSWERS.md`, under "Before I asked". Save the file before you ask for any drawing.

1. **One decision.** Which three apps. Three apps you know well may all be the same shape. Pick one that is very different. Say which you chose and why.
2. **One prediction.** Which of your three will turn out to have no kitchen of its own, or to be a different shape from what it looks like? Write one name and one reason.

## Step 1: Draw the app you know best

Pick one thing you do in it, one tap: sending a message, searching a place. Before you ask, write one line each for the four parts, on paper or at the bottom of `ANSWERS.md`: what is the dining room, is there a kitchen, is there a storeroom, are there suppliers. Guess. You will check Claude's drawing against it.

Then ask Claude to draw the app as a text file in `drawings/`, with your tap. It should name the parts, say where each one runs, and write the ticket for your tap. Claude may say "I read this as BUILD". Here that means a drawing, no app.

Open the file. You should see something like this, from a made-up student's bus app:

![A drawing in a file: four parts in square brackets, a ticket with five lines](readme-pictures/1-drawing.png)

Read the ticket line by line. Which of the five lines can you check against what you know?

<details>
<summary>My drawing has one box called "the cloud"</summary>

Which of the four parts is that box? Is it the waiter, the kitchen or the storeroom?
</details>

## Step 2: Draw an app you are not sure about

**Each drawing is its own job.** Start a new conversation in the Claude panel for it, and for the third. The first drawing stays in its file, and a short conversation spends less of your limit.

Same way, with an app you picked because you can't say what it has inside. Guess the four parts first, then ask for the drawing.

Look at the kitchen. Whose computer is it on? Does it have one of its own at all?

If Claude marks parts as a guess because it can't see inside the app, keep that mark. A drawing that says "guess" is more honest than one that doesn't.

<details>
<summary>My three apps are all the same kind</summary>

Which one of them could you use with no internet? What does that say about its parts?
</details>

## Step 3: Draw the third, and find the odd one

Draw the third app the same way. Now put the three side by side.

Write one sentence in `ANSWERS.md`, under "Looks like X but is Y": one app, what it looks like, what it really is, and the part that shows it. Compare with your prediction. Were you right?

Fill the table under "My drawings": the file, the shape and the part you're least sure of, for each app. `WIRING.md` says what each of the seven shapes is. Choose the nearest one. If an app fits between two, name both and say why.

<details>
<summary>I can't tell which app is the odd one</summary>

Which of the four parts does one of your drawings have none of? What would that app do on a phone with no internet?
</details>

## Step 4: Count the tickets yourself

Pick one of the three that has a web version. Open it in Chrome, and open the developer tools on the Network tab. Choose one action, like typing in a search box, but don't do it yet.

If a cookie banner covers the page, choose the button that refuses. Clear the list with the round button with a line through it, at the top left of the tab. Do your action.

How many tickets? The bottom of the tab shows the total, like "12 requests". Read the first digit of each status number. Then click the first line. In its **Headers** tab, the **Request URL** starts with the name of a site, like `www.bbc.co.uk`. That's whose kitchen it went to.

Some apps never stop sending. If you can't count, write why in place of the number: that's a fine answer. If the site asks you to prove you're human, you did nothing wrong. Count that page's tickets and say so, or use another app.

Don't paste a ticket into a conversation, because it may carry something about you. Describe it to Claude in words if you want help.

<details>
<summary>I got a different number than I expected</summary>

Is a picture or a style file a ticket too? What was it for, and is it data? Every line is a ticket, so count them all, and say how many were only pictures or style.

A line in red marked "failed" or "blocked" has no number, because no answer came back. Often a tool in your browser stopped it. Count it and write "no answer".
</details>

## Step 5: Ask Claude to disagree

Pick one drawing you think is nearly right. Tell Claude what you suspect is wrong with it, and ask it to disagree with you. Don't accept the first drawing as it is.

Decide who is right, change the drawing if you agree, and write what you asked, what it said and what you chose under "Where Claude disagreed".

<details>
<summary>What an answer looks like: ours, about WhatsApp</summary>

> **Where I disagree.** The arrows already go kitchen, push, friend. [...] Think of the push service as a **doorbell**. It tells your friend's phone, "something is waiting, wake up." [...] If your friend has WhatsApp open, the kitchen delivers straight to their phone.
</details>

<details>
<summary>I accepted Claude's first drawing</summary>

Say what you think is wrong with the drawing. Then ask Claude to disagree with you.
</details>

## Step 6: Read a template

Open `menu/` and pick the template that looks most like one of your apps. In its folder, open `WIRING.md` and read only the first table, "Parts and where each one runs". That's its drawing. Skip the words you haven't met yet.

Then ask Claude to explain what changes between that drawing and yours. Don't change anything in `menu/`.

Which change would matter most for your app? Write it under "The menu".

## Evidence

Claude can't see your browser. Fill in the four lines under "Evidence" in `ANSWERS.md`, from step 4. A made-up student's looked like this:

![An Evidence part filled in, with the number of tickets and the whose-kitchen line](readme-pictures/3-evidence.png)

You can also drag a screenshot of only the Name and Status columns onto `evidence`, in the list on the left of VS Code.

## Send it

Open this challenge on the course's Exercises tab. Send exactly three drawings from `drawings/`, as `.md` or `.txt` files, and your `ANSWERS.md`. The course checks their shape. Each drawing needs at least three parts in [brackets] and the word "ticket". If an app has only one or two parts, or its tap sends nothing, say why in a sentence. `ANSWERS.md` needs two lines under "Before I asked", three rows in the table, the "Looks like X but is Y" part filled, and in Evidence the number of tickets or why you couldn't count them. It can't tell if a drawing is right, so the self-check below is the real check.

## Self-check

- Did you write your three apps and your prediction before the first drawing?
- Does each drawing show the parts, where each runs, and what one tap sends?
- Is the "looks like X but is Y" sentence in your own words, and does the reason point at a part?
- Did you count the tickets from your own browser, and is the number, or why you couldn't count, in `ANSWERS.md`?
- Can you say which of your three has the fewest parts, and why that is enough for it?
- Did you ask Claude to disagree with one of your drawings, and what did it say?

## Going further

Pick a fourth app of a very different shape, like a calculator. Say what each part would be if it had that part.

## Key learning points

Answer these in `ANSWERS.md`, about your own drawings.

1. Which part is in your drawings that you didn't know the name of before today?
2. Pick one app that needs a password or a key. Which part keeps it safe, and which part must never hold it?

## What is made up

The bus app, bank and podcast drawings and the answers shown in the pictures are a made-up student's. The three apps you draw are real.
