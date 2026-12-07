## **Instructions**

### **Step-by-Step: Getting Set Up**


**1\. Click the green "Use this template" button**

This creates a brand new repository under your own GitHub account, pre-loaded with the starting files.

**2\. Name your repository**

Use this naming convention:

`nyu-f26-lastname-firstname`

**3\. Click "Create repository from template"**

GitHub copies the files and takes you to your new repo page.

**4\. Click the green "Code" button → "Create Codespace"**

**5\. Wait about 15 minutes while it boots up**

This is normal. Codespaces is spinning up a virtual computer for you in the cloud, installing dependencies, and opening VS Code in your browser. Grab a sip of water while it loads.

**6\. You're ready**

When the browser tab opens to VS Code, open the `style.css` file in the file explorer on the left. The base styles are already written for you, and each rule has **STEP** comments showing where the grid properties go. That's your starting point — we'll type the grid code together in class, one step at a time.

---

## **GitHub Codespaces — A Brief Guide**

### **What Is It?**

Codespaces is a development environment that runs entirely in your browser. Instead of installing software on your own computer, you get a virtual computer in the cloud — pre-configured and ready to code — that you access through a web browser. Microsoft (which owns GitHub) hosts it.

### **What It Saves Us From**

Normally, getting a development environment set up requires installing and configuring a bunch of tools:

* A code editor (VS Code)  
* A terminal (command line)  
* Git (version control)  
* Node.js, Python, or whatever runtime the project needs  
* Extensions, themes, settings

Each one of these can break in unique ways depending on your operating system, your computer's permissions, or just bad luck. **Codespaces eliminates all of that.** You click one button and you're in a fully working environment. No "it works on my machine" problems.

### **How It Works (High Level)**

1. A project lives in a GitHub repository.  
2. You click the green **Code** button and select **Open with Codespaces**.  
3. GitHub spins up a lightweight virtual machine running Linux, installs the project's dependencies automatically, and opens a browser-based version of VS Code.  
4. You code, save, and commit just like you would on your local machine.  
5. When you're done, you stop the Codespace. Next time you come back, everything is exactly where you left it.

The environment is defined by a file called `devcontainer.json` (or `.devcontainer/`) in the repository. It's like a recipe that tells GitHub "this project needs X, Y, and Z."

### **The Catch: It's Slow to Start (And Why)**

A cold start takes **1–3 minutes**. Here's why:

* **A new virtual machine has to boot.** Codespaces isn't "running" until you open it. There's no always-on computer — one is created for you on demand. That means spinning up an OS from scratch.  
* **Your dependencies install.** If the project requires packages or libraries, Codespaces runs the install process when it starts. This is the same `npm install` or `pip install` you'd run locally — it just happens automatically.  
* **Extensions and settings sync.** VS Code loads your extensions, themes, and preferences from your GitHub account.

**Once it's running, it's fast.** The delay is only on the first launch of the day (or after you've manually stopped the Codespace). If you keep it open between sessions, there's no wait.

### **Tips**

* **Don't close your Codespace mid-session.** Just leave the tab open. If you close it, stop the Codespace from the GitHub dashboard so it doesn't eat into your monthly usage hours.  
* **Your work is saved automatically.** Even if the Codespace stops, the files are stored on GitHub. You won't lose anything.  
* **You get a fixed number of free hours per month** through the GitHub Student Developer Pack. A cold start uses some of those hours just booting up, so it's worth keeping one Codespace alive while you're actively working.  
* **If you need to work offline,** you can always install VS Code and Git locally instead but it does take some set up — Codespaces is a convenience, not a requirement.


What type of data you're displaying
- I tried to create 6 road signs, each of which contain 4 fields:
  - Name: the name of the sign
  - Category: whether it is a regulatory or warning sign
  - Meaning: what the sign means
  - Action: what the driver should do in response

How your JavaScript creates the HTML
- "script.js" stores the signs in an array called "signs"
- It finds the empty "div id = 'content-container'" in the index.html using "document.getElementByID()"
- It loops through the array with "forEach()"
- For each sign, it creates a div, and h3, and 3 "p" elements with "document.createElement()"
- It fills in the text wtih textContent and adds classes with className so the cards use my style tile css
- It uses appendChild() to put each piece inside the card, and then puts the card inside the container

Any challenges you encountered
- It was very tricky and frustrating to figure out how the "document.getElementByID()" and looping through "forEach()" all worked together... I had a lot of back and forth with Claude on figuring out how it worked and how to properly loop everything. 


## Structure Audit — [10/26/26]

Does it exist?
- Yes, all of my sections exist.

Is it visible?
- Yes, all of my sections are visible.

Does it match the mock up?
- MOST of the same content is there. I have yet to figure out how to add images to their respective locations.

Is the heading right?
- Yes, the headings seem to be right.

**Fixed today:**
- Cleaned up some typos and the fonts section in my index.html
- Cleaned up some typos and syntax in my style.css
- Realized that my fonts weren't actually connected, so I inserted the appropriate google links for the fonts that I used 

11/1/26 Update:
This week, I used CSS grid and felxbox to make my page start to match my mock-up. The page shell, hero section, card row, step row, and sign library are now grids. The nav and the hero buttons use flexbox.

mock-up link: https://cdn.phototourl.com/member/2026-11-02-40932df8-f577-480f-aff2-a586acda11af.png

Which sections did you grid, and which did you leave in normal flow? Why?
- I turned the "more ways to practice," "how a lesson works," and the "sign library" sections into a grid on the desktop version because it makes a better use of the available space. If I stuck with the column, then I think it would've taken up an unecessary amount of space, which would make the user scroll more than necessary.
Where did you use Flexbox instead of Grid, and why?
- I used flexbox in the header/nav and the hero section buttons. In the header, my logo sits on the left and the nav links/buttons sit on the right... or at least that's what I intended to do... but I'm still struggling to figure out the html. Regardless, I chose this route because this is what is commonly seen on most websites' navbars (i.e., logo left and nav buttons right)
What's one thing in your layout that still doesn't match your mockup?
- My navbar/logo orientation are still stacked on top of each other and I still need to figure out how to make visible cards for each of the grid items.


Week 12 [12/6/26]

AI-Use: I had Claude double-check my code to ensure that everything looked okay. I did consult Claude to teach me how to animate the drop-down animation/transition of my "show answer" buttons because I wasn't entirely sure how to do that on my own. But for the rest of the animations on the website, I referenced and "copied" some bits from the completed code that we worked on in class last week. 

Week 11 [11/29/26]

**Main user story:** As a new driver, I want to learn what road signs mean before I get on the road so that I feel confident and know what to do when I see one.
**Live page:** [\[GitHub Pages link\]](https://shady-skeleton-jr7q4vw99j4xcqrpj-5500.app.github.dev/index.html)

**Punch list results**
- Must-ship items finished: Sign Library must be functional/responsive (story audit + user test), More than just my landing page because right now, everything is on my landing page (story audit), Sign Quiz (User Test)

- Items I cut, and why: Ended up cutting anything simulation related because it was too big for the scope of this project.

**What my user test showed:** What did your tester struggle with, and what did you change because of it? 
- My user struggled with finding the sign library. After clicking the sign library button, they expected to be redirected to a new page, but since my "sign library" button did not do anything, they were left a little confused. I ended up adding an entirely new page dedicated to the sign library and I made sure that all link buttons are functional and responsive.

**What changed since my Week 4 mockup, and why (if anything):**
- I ended up cutting out all the simulation content because it did not fit within the scope of this project. However, I will continue to develop it outside of this class for my thesis project.

**The hardest problem this semester, and how I solved it:**
- I think the hardest problem this semester was honestly figuring out how to link buttons to a new page AND working on the sign quiz cards. Fortunately, referencing the class code-alongs and working with Claude really helped me piece together how to get the proper syntax and commands. Particularly, I went back and forth with whatever we covered in class (especially the completed codespace) and my codespace to see if there was anything I could "copy" over and apply for my project.

**What I'd build next if I had more time:**
- I would want to build out more pages for my website and include fancier features and animations 

**AI use:**
- I used Claude throughout the semester. It helped plan and write my HTML, CSS, and JavaScript (layout, sign cards, show answer, search, splitting the site into two pages), and it helped me fix Git sync errors and CSS bugs. Whenever I couldn't bridge the gap between my project and the code-alongs from class, I would ask Claude to help me piece together how to fix or create newer components/portions of my website. 

Week 11 [11/29/26]

USER STORY AUDIT

MAIN STORY: To encounter and review pop-up highlights for traffic signs AND replay and review traffic scenarios within the driving simulator interface. 

Criterion 1: Review Pop-up Highlights
  Status (🟡):
  Notes: Althought users can't encounter and review pop-up highlights for traffic signage WITHIN a driving simulation, they are still able to review them like flashcards on the main landing page. 

Criterion 2: Replay and review traffic scenarios
  Status (❌):
  Notes: Was not able to get that far into my original project idea

Criterion 3:
  Status (✅ / 🟡 / ❌):
  Notes:


USER TEST NOTES (filled in by the maker)
Maker: Noah
Tester: Kelly

Who the user is (one sentence): People who are learning about the basics of traffic laws and traffic signage

Task 1 (full main story): Learn about each of the differnt traffic signs
  Completed?  Yes
  Where they hesitated or got stuck: Tried to click on the "sign library" 
  What they said they expected: They expected to be taken to the sign library.

Task 2: Search for a specific traffic sign (e.g., "School Zone") that you want to review
  Completed?  Yes
  Where they hesitated or got stuck: Did not hesitate or get stuck
  What they said they expected: N/A

Task 3 (optional):
  Completed?  Yes / With trouble / No
  Where they hesitated or got stuck: N/A
  What they said they expected: N/A

Tester's one-line takeaway (ask them at the end):
"The one thing I'd fix first is making it so that clicking on the 'sign library' button actually takes you to the sign library"  

PUNCH LIST

MUST SHIP (aim for 3–5 items; note where each came from: story audit or user test)
- Sign Library must be functional/responsive (story audit + user test)
- More than just my landing page because right now, everything is on my landing page (story audit)
- Sign Quiz (User Test)

NICE TO HAVE
- Micro-animations
- Graphics (AI-generated graphics?)

CUT (item, then why)
- Driving Simulation: Unfortunately, this portion did not fit the scope of this project. But I will continue to explore it outside of this class for my Thesis project!
- Driving Lesson Cards: Did not fit the scope of this project.

Week 10 [11/22/26]

**Event Plan**
- User story: As a new driver, I want to search for a sign by name so that I can quickly check one I just saw on the road.
- **The event: `input` on the search box (`#sign-search`). It fires every time I type or delete a letter, so the cards update while I'm typing.
- State: `searchText`, which starts at `""` so all 6 signs show. It's new, and it works alongside my Week 9 state `openSign`.
- My function: `matchesSearch(sign)` answers "does this sign's name or category have the search text in it?" It takes one sign from my array and returns true or false.

What changed:
I added a search box to my Sign Library. Typing fires an `input` event that updates `searchText` and calls `render()`, so only matching signs show, with a "Showing X of 6 signs" count. I also added `matchesSearch(sign)` and a message when nothing matches.

Why redraw on every event:
`render()` already draws the cards, count, and message from the state, so my handler just changes `searchText` and calls it. If the handler changed the page itself, those pieces could stop matchin

What was hard, and what I tried:
If I opened Stop and then searched "yield," Stop disappeared but the message still said "Checking: Stop." I fixed it by setting `openSign` back to `"none"` in the search handler

What happened when I tried to break it:
At the start I saw all 6 cards and "Showing 6 of 6 signs." Typing `stop` showed 1 card and "Showing 1 of 6," and `warning` showed 2. `STOP` and `   stop   ` still found Stop. `xyz` showed "Showing 0 of 6" and the no-match message, and clearing the box brought all 6 back. In the Console, matchesSearch(signs[0]) was `true` with an empty box and `false` after typing "yield"

What I learned or changed my mind about:
An empty search matches everything, because every string "includes" an empty string. I also learned two events can change state and both just call `render()`.

Question for Joey:
Is it okay that searching closes the open answer, or should the answer stay open if that sign still matches?

Next week's goal:
Publish my site so I can add the Live site link, and add the missing logo and card icons.


Week 9 [11/15/26]

**Render Plan**
- **User story:** As a new driver, I want to guess what a sign means before I check the answer, so that I actually test myself instead of just reading.
- **State:** Which sign's answer is open (`openSign`). It starts at `"none"`, so every answer is hidden.
- **What changes it:** Clicking "Show answer" on a card sets `openSign` to that sign's name. Clicking "Hide answer" on the open card sets it back to `"none"`. Clicking a different card's "Show answer" switches `openSign` to that sign
- **What render() draws:** The sign cards in `#content-container`, rebuilt from my `signs`
- **The if inside the loop:** For each sign, if its name matches `openSign`, it adds the "What it means" and "What to do" lines, turns the card yellow, and makes the button say "Hide answer". Otherwise it only shows the name, category and a "Show answer" button
- **What else render() works out:** The message above the cards. It says to guess and check when nothing is open, or "Checking: [sign name]" when a card is open.

**What changed:**
I changed my quiz mode from one button that hid every answer at once to a "Show answer" button on each card. Now you can check one sign at a time.

**Patching vs. rendering:**
Before, my click handler changed the page directly by adding a class and changing the button text, and the cards were only built once. Now the click only changes `openSign` and calls `render()`, which clears the cards and rebuilds all of them

**What was hard, and what I tried:**
It was confusing at first that the click listener goes inside `render()`, because the buttons get deleted and rebuilt every time. I also had to remember that writing `function render()` doesn't do anything until you call `render();` at the bottom.

**What happened when I tried to break it:**
At the start, all 6 cards showed with no answers and every button said "Show answer." I clicked Show answer on Stop and it turned yellow, showed the answer, and the message said "Checking: Stop." I clicked the same button 10 times and it just switched between open and closed, and there were always 6 cards

**What I learned or changed my mind about:**
I learned it's easier to just redraw everything from the state than to fix pieces of the page one at a time

**Next week's goal:**
Publish my site(?) so I can add the Live site link, and add the logo and card icons to match my mockup one (or improve it).

**AI Use**
Again, I consulted Claude to help me understand the render() function and how/where to start in updating parts of my script.js code. From what I remember from class on Monday (11/9), I was able to transfer over some of what we did in the code along, but there were some parts I was unsure about how to apply for my project, so I had Claude look at the code along example and my project, and I had it help me bridge the gap between. I also had Claude do checks on my code to find any errors in syntax/structuring so that the live website ran properly. 


At the start: Does the page match your starting value before anyone touches it?
- Yes, I believe it does

In normal use: Does it respond correctly each time?
- Yes

At the limit: Click the same thing ten times. Click things in an order you didn't plan for. Does the page still make sense?
- After limit testing, I did not encounter any severe or noticeable breaks or unaccounted for glitches.

Does it agree with itself? Does every count or message match what's actually on the screen?
* Yes(?)



Week 8 [11/2/26]

** State Plan ** 
- **User story:** As a new driver, I want to hide the answers in the sign library so that I can test myself on what each sign means before I hit the road.
- **What does the page remember?** Whether the answers are hidden or showing.
- **What does it start at?** `false`, so the answers are showing when the page loads.
- **What changes it?** Clicking the "Hide answers" / "Show answers" button.
- **What does the user see?** In quiz mode the "What it means" and "What to do" lines disappear, the sign cards turn yellow, and the button and message text change.
- **What does the `if/else` decide?** If answers are hidden, it turns quiz mode on and changes the button to "Show answers". Else, it turns quiz mode off and changes the button back to "Hide answers".

**What changed:**
**What was hard, and what I tried:**
  My first idea was a hover effect on the "Start practicing" button, but I found out hover is just CSS (`:hover`) and doesn't need a `let` variable or an `if/else`, so it wouldn't count for this assignment. I switched to show/hide because it actually helps someone learning signs. The `!answersHidden` line was new to me. I had to understand that it just flips true to false and false to true. Git has also been hard for me in general.
**What happened when I tried to break it:**
  At the start, the page loaded with all the answers showing and no red errors in the Console. In normal use, one click hid the answers and the Console showed `answersHidden: true`, and another click showed them again with `false`. I clicked the button really fast more than 10 times, and the button text matched what was on the screen.
**What I learned or changed my mind about:**
  Changing a variable doesn't change the screen by itself!
**Question for Joey:**
  The Quiz thing wasn't originally in my mockup... I just added it since it would be a feature that you would see on a separate dedicated library page for the road signs... should I add this to my mock up file?
**Next week's goal:**
  Publish live site, tidy up some visual designs with the help of Claude, and fix any broken interactions/navigation
**AI use:**
  I worked with Claude to come up with some ideas for interactive change state features on my landing page since I originally did not have much. I also worked with Claude to get a better understanding of how to do the variable change for the quiz mode/hide answers. 