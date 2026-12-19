# danielkwon.dev

My portfolio, built as a room you can walk into: a desk at night, beside a window over a rainy city. Instead of scrolling through a page, you look around and click things.

**[Visit danielkwon.dev →](https://danielkwon.dev)**

https://github.com/user-attachments/assets/d775b3f3-6306-4ea0-8d04-a444e2c661a2

> The source code is private. This repo shows what the site is, what it's built with, and how I built it with AI agents.

## Why a room instead of a page

Most portfolios I'd seen were static: a page listing what someone has done. I wanted mine to give visitors a sense of who I am, which is hard to get from a wall of text. So I built my "desk" instead. You can turn over the photos on my cork board to read the story behind each one, or type `about` into the computer and get to know me that way.

I had never done 3D before. I connected Claude to Blender through an MCP server and used it to build the scene and bring in models from Poly Haven. My part was planning the design, checking and fixing what it made, and putting it into the site.

The hardest part was that Claude followed my plan to the letter, yet the result often wasn't what I had pictured. Take the notepad, which lists my projects. I pictured it opening in a view of its own, with nothing else in the room clickable while you read. Claude built what I had described, but my posts ended up on the same notepad, and you could still click the cactus and other objects behind it. I got closer by breaking my instructions into smaller, more specific steps. That taught me something I now use every day: the clearer the instructions, the closer the AI gets to what you have in mind.

Now the notepad has its own view, and my posts sit on a bookmark that slides out of my C/C++ book. What you can find in the room:

| In the room | What you find |
|---|---|
| The cork board | Three photos from my journey: my first hackathon win, Beecoming day, when I graduated from Hive Helsinki, and leading a team at the Agentic AI Foundation hackathon. Click a photo for the story on its back. |
| The computer | A working terminal. Type `about`, `projects`, `posts` or `help`. |
| The notepad | My projects and hackathons, handwritten. |
| The C/C++ book | A bookmark slides out with my posts. |
| The certificate | My certificate from Hive Helsinki. |
| The music player | A handful of songs to listen to, with the rain mixed in underneath. |
| The mug | Click to take a sip. Five sips empty it. |
| The cactus | You can water it. Not too much. |
| The window | A closer look at the city outside. |

<table>
<tr>
<td width="50%"><img src="images/board.jpg" alt="The cork board: three photos, a 'Get to know me' card and two sticky notes"></td>
<td width="50%"><img src="images/terminal.jpg" alt="The computer's terminal after typing about"></td>
</tr>
<tr>
<td width="50%"><img src="images/notepad.jpg" alt="The notepad held up, listing projects and hackathons"></td>
<td width="50%"><img src="images/bookmark.jpg" alt="The bookmark out of the C/C++ book, listing posts"></td>
</tr>
</table>

## Built with

| Area | What I used |
|---|---|
| 3D | three.js (WebGL), glTF models from Blender and Poly Haven, bloom post-processing |
| Page | One `index.html` in plain JavaScript, no framework. The notepad, bookmark, terminal and the backs of the photos are drawn on canvases. |
| Sound | Web Audio API: rain that drops under the music, keyboard clicks, a coffee sip |
| Assets | Python scripts that build the rain loop, the key sounds and the city picture |
| Build and hosting | A build script that fingerprints files for long caching and writes Content Security Policy hashes. Cloudflare builds and publishes the site on every push to `main`. |
| Testing | Headless Chromium scripts that click through the room, and checks on real phones and PCs |

It works for every visitor, not just those on a fast machine:

- **Static view.** A plain page version, chosen automatically for devices without WebGL or that would struggle, and one click away for anyone else.
- **Reduced motion.** If the visitor's system asks for less motion, things appear instead of animating.
- **Keyboard.** Shortcuts C (computer), M (music), Z (board), V (notepad) and Esc, and labels on the buttons for screen readers.
- **A fast first look.** A picture of the opening view shows while the room loads.
- **Fallbacks.** If a file fails to load, the room still works, with generated rain, a drawn city or a simpler object.

**Lighthouse (December 2026):** 100 for accessibility, best practices and SEO, on both desktop and mobile. Performance is in the 70s on both, the cost of setting up a real-time 3D room. On desktop, the first view still appears in about half a second with no layout shift.

## How I built it with AI agents

I led the project, with Claude agents as the team that built it.

| Who | What they did |
|---|---|
| Me | Planning (together with Claude Opus 5.5 at high effort), the design, verifying every change, and testing on real devices |
| Claude Sonnet 5.5 and Claude Opus 5.5 (medium effort) | Writing the code |
| Claude Opus 5.5 | The design configuration |

### The harness

The agents ran in [Claude Code](https://claude.com/claude-code) in a Linux terminal on my Windows PC, with these tools around them:

- **Blender MCP.** An MCP server that connects Claude Code to Blender on Windows. Through it, an agent could look at the scene, build and adjust models, bring in models and textures from Poly Haven, and export them for the web. The mug, cactus, computer, speakers, floor lamp, radiator and music player were all made in Blender for this room. For exact one-off jobs, such as swapping a texture inside a `.blend` file, the agents ran Blender headless from a script instead.
- **Headless Chromium.** After each change, an agent opened the room in a browser with no window, clicked through it and took screenshots for me to review. The same setup renders the picture that shows while the room loads.
- **GitHub CLI** for commits.
- **Skills.** I used `/btw` to ask quick side questions while an agent kept working, and `/security-review` to check changes for security problems before they went live.

### How a change went live

1. I planned it with Opus 5.5.
2. An agent built it and tested it headless.
3. I reviewed the screenshots and tried it myself, on my phone and my PC.
4. Only then was it pushed to `main`, which publishes it.

Every commit in the private repo is co-authored by Claude.

## Credits

3D models and wood textures from [Poly Haven](https://polyhaven.com) (CC0). Music from [Pixabay](https://pixabay.com). Rain by InspectorJ on [Freesound](https://freesound.org/people/InspectorJ/sounds/346641/) (CC BY 4.0), keyboard sounds from [OpenGameArt](https://opengameart.org/content/keyboard-soundpack-1-typing-and-single-keystrokes) (CC0), a coffee sip by aldenroth2 on Freesound (CC0). City photo by Haoyi Qiu on [Unsplash](https://unsplash.com). Handwriting font [Caveat](https://github.com/googlefonts/caveat) (SIL Open Font License). The full list is under **Credits** on the site.
