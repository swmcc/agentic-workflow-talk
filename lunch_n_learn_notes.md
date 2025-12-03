# Agentic Coding - Speaker Notes

These are talking points, not a script. Use your own words, but hit these beats.

---

## Slide 1: Title
**🚀 Agentic Coding - Developer-Led, AI-Accelerated**

"Thanks everyone for coming. I know lunch & learns can sometimes feel like homework, but I promise this one's different. This is something I've been genuinely obsessed with for the past year, and I think it's going to change how all of us work. Not in a fluffy 'the future is here' way - in a practical, Monday-morning way."

"Let's get into it."

---

## Slide 2: Who I Am
**👋 Who I Am**

"Quick bit about me - I've been writing code professionally for 26 years now. Which, fun fact, means I've been doing this longer than Stef has been alive. Sorry Stef. And I'm older than Jai and Edmond... combined? Actually, let me not do that maths publicly."

"But here's the thing - after 26 years, you'd think I'd just want to write code and go home. But I've always been more interested in HOW we work than just WHAT we build. The tools, the processes, the workflows. That stuff fascinates me. And right now? That's where all the interesting stuff is happening."

---

## Slide 3: Shifts I've Seen
**⏳ Shifts I've Seen**

"So let me take you through what 26 years of shifts looks like..."

"Late 90s - I started when we literally had no version control. You'd copy a folder, name it 'project_final_v2_REAL_final', and pray nobody else was editing the same file. It was chaos."

"Then through the 2000s we got proper version control. CVS, then Subversion, then Git came along and changed everything. GitHub made collaboration actually pleasant."

"Same era - we went from waterfall, where you'd spec everything for 6 months then build it, to XP, to Agile. And then Agile became 'Agile' - you know what I mean. The air quotes version where you do standups but nothing else."

"2010s - everything went to the cloud. Then serverless. Our infrastructure completely transformed."

"And now? AI-assisted development. Which brings me to why we're here."

"Every single one of these shifts had people who rode it well and people who got left behind. The difference wasn't intelligence or talent. It was intentionality. The people who thought carefully about HOW to adopt the new thing, not just WHETHER to adopt it."

---

## Slide 4: Shifts Inside the Code
**🔧 Shifts Inside the Code**

"And that's just the big industry stuff. Inside our actual codebases, there's been just as much churn."

"Remember CGI scripts? Perl scripts in a cgi-bin folder? Then mod_perl came along, then PHP took over the world for a while."

"We went from writing raw SQL everywhere to ORMs being the answer to everything, and now half of us are back to writing raw SQL because the ORM was too slow. The cycle continues."

"Architecture patterns - spaghetti code to MVC to MVVM to... honestly, 'it depends' is the real answer now."

"Testing - we went from no tests, to TDD being a religion, to BDD, to... 'we should really write more tests'. Sound familiar?"

"And JavaScript - I remember when JS was literally just for detecting which browser someone was using. Now it runs servers, mobile apps, probably someone's toaster."

"Point is: change is the constant. The skill isn't knowing the current thing. It's knowing how to adapt to the next thing."

---

## Slide 5: The 2024-2025 Shift
**⚡ The 2024-2025 Shift**

"So what's actually different about right now?"

"Copilot came out a few years ago and everyone thought that was the revolution. Autocomplete on steroids. And it was useful, but it was still just... suggestions. Fancy autocomplete."

"What's happened in 2024 and 2025 is fundamentally different. These tools don't just suggest - they reason. They can hold context. Gemini's got a million token context window - that's entire codebases, entire projects, held in memory while it works with you."

"And the agents - they don't just suggest code, they can execute multi-step tasks. Create files, run tests, make commits. Actually DO things."

"This changes how senior developers work. Or at least, it should. But only if we're intentional about it."

---

## Slide 6: This One Feels Different
**⚠️ This One Feels Different**

*Slow down here. This is the weight of the talk.*

"I want to be real with you for a second."

"I've seen a lot of shifts in 26 years. Version control, agile, cloud, containers, serverless. I've been through all of them."

"This one is the biggest. By far."

"And it's not just about whether we adopt it. Everyone's going to adopt it in some form. The question is whether we adopt it CORRECTLY."

"Get this right, and you get massive leverage. You become significantly more productive, you can tackle bigger problems, you can move faster without sacrificing quality."

"Get it wrong? You're generating technical debt at a scale we've never seen before. AI can produce bad code REALLY fast. And if you're not careful, you'll ship that bad code just as fast."

"That's the stakes here."

---

## Slide 7: We've Lost the Narrative
**😬 We've Lost the Narrative**

"Here's what frustrates me though. The hype cycle has completely taken over the conversation."

"Every other headline is 'AI will replace developers'. Spoiler: it won't. At least not the way they mean."

"Or 'just prompt it and ship' - like that's a development methodology."

"Or my favourite: 'vibe coding is the future'. Just vibe with the AI, it'll figure it out."

"And here's the problem - developers and engineers have lost control of this story. The narrative is being driven by Twitter threads and LinkedIn influencers and people who've never shipped production software."

"We need to take it back. We need to be the ones defining what good looks like here. That's partly why I'm giving this talk."

---

## Slide 8: Myth
**🚫 Myth: "AI Codes For You"**

"Let's kill this myth right now: AI does not code for you."

"AI accelerates. It amplifies. But YOU still architect. YOU still design. YOU still direct."

"The question isn't whether you'll use AI - you will, everyone will, it's already everywhere. The question is HOW you'll use it."

"And that's what the rest of this talk is about."

---

## Slide 9: Vibe Coding
**🎨 Vibe Coding**

"Let me be fair to vibe coding for a second, because it does have a place."

"Quick MVP you're throwing together for a demo? Vibe code it. Spike on a new technology you've never used? Vibe code it. Learning something new and just want to see how it works? Vibe code away."

"For throwaway stuff, exploration, learning - it's great."

"But for production software? For code that other people have to maintain? For systems that need to be reliable?"

"Loose prompts give you unpredictable output. Accepting whatever the AI spits out first means you're accumulating debt with every commit. No constraints means your architecture becomes a mess."

"Now look - this might change. Maybe in two years the AI will be good enough that vibe coding produces production-quality code. But that's not today. Today, we need something better."

---

## Slide 10: Vibe Coded Example
**😅 Vibe Coded**

"Let me show you what vibe coding actually produces."

"Prompt: 'write me a function to process user data'. Nice and vague, just vibing."

"And look what we get... No types anywhere. Magic strings like 'active' that could be typo'd anywhere. This weird `== True` comparison that's a Python anti-pattern. And the function is called 'process' - process WHAT? What does this even do?"

"An AI wrote this. An AI will also happily write the bugs this creates. And you'll ship it because hey, it works."

"This is what happens when you don't constrain the AI."

---

## Slide 11: Agentic Coding
**🎯 Agentic Coding**

"Agentic coding is different. And this isn't theoretical - this is where the workflow is RIGHT NOW for people doing this well."

"The adoption in 2024 and 2025 has been explosive. This has genuinely changed everything about how I work."

"The core idea: YOU drive the process. The AI is powerful, incredibly powerful, but you're in the pilot's seat."

"You break down tasks clearly before prompting. You give structured prompts with real constraints. You iterate - you don't accept first drafts. And you review everything. Human review at every step."

"The AI is the engine. You're the pilot. And pilots don't just let the plane fly itself into mountains."

---

## Slide 12: Agentic Output
**✨ Agentic Output**

"Same task, different approach."

"Look at the prompt: 'Extract active users into typed dataclass, handle missing keys, use comprehension'. Specific. Constrained. I've told it exactly what I want."

"And look at the output. We've got a proper dataclass with types. The function has a clear name that says what it does. Type hints on the parameters and return value. A docstring. Uses `.get()` to handle missing keys safely. List comprehension like I asked."

"Same AI. Completely different output. The difference? Constraints."

"This is the aha moment: the AI is capable of producing good code. But YOU have to drive it there."

---

## Slide 13: The Toolbelt
**🧰 The Toolbelt**

"So what tools am I actually using?"

"It's not one tool. It's a system. That's the key insight."

"Gemini CLI is my primary right now - Gemini 2.5 Pro with a million token context, runs right in the terminal where I live anyway, free tier is generous enough for real work, and it supports MCP servers for extending it."

"But the real power is custom agents. I've got agents for commit messages, for creating merge requests, for code review, for refactoring. These aren't generic - they're built for how I work, for our codebase, for our conventions."

---

## Slide 14: The Magic Folders
**📁 The Magic Folders**

"Here's how this actually works in your project."

"Both Gemini and Claude look for config in your project root. Gemini uses a `.gemini` folder, Claude uses `.claude`. Same concept, slightly different structure."

"In there you've got your context file - GEMINI.md or CLAUDE.md - which tells the AI about your project. And you've got a commands folder where your custom agents live."

"See how the commands can be namespaced? `git/commit.toml` becomes `/git:commit`. Keeps things organised."

---

## Slide 15: Context Files
**📝 Context Files**

"The context file is your project's instruction manual for the AI."

"You tell it what the project is - 'Python 3.12 API using FastAPI and SQLAlchemy'. You tell it your code style - 'use dataclasses for DTOs, type hints everywhere, conventional commits'. You tell it how to run things - 'pytest tests/ -v'."

"And here's the magic: this context is loaded automatically on every single prompt. You don't have to repeat yourself. The AI just knows."

"This is huge. It's the difference between the AI being a random stranger and being a team member who's read the docs."

---

## Slide 16: Custom Commands
**⚙️ Custom Commands**

"Custom commands are where it gets really powerful."

"This is a real example - a commit message agent. It's just a TOML file with a prompt."

"See this `!{git diff --staged}` bit? That actually runs the shell command and injects the output into the prompt. So the AI sees your actual staged changes."

"Then the prompt tells it exactly how to write the commit message. Conventional commit format, keep it under 72 chars, add a body if it's complex."

"Now I just run `/git:commit` and get perfectly formatted commit messages every time. No more 'fix stuff' commits."

---

## Slide 17: Agents in Practice
**🤖 Agents in Practice**

"Here's what my agent setup looks like in practice."

"`/git:commit` - we just talked about that. Conventional commits, consistent messages."

"`/mr:create` - this one writes the merge request description for me. It looks at the commits, links the relevant issues, even suggests reviewers based on who's touched that code recently."

"`/review:code` - before I even push, I run this. It's like a pre-human code review. Catches obvious issues, style violations, potential bugs. Stuff I'd be embarrassed to have a human reviewer find."

"`/refactor:extract` - when I need to extract a method or move code around, this handles the tedious transformation. I just tell it what I want, give it constraints, and it does the grunt work."

"These are MY agents. My rules. My guardrails. That's the point."

---

## Slide 18: The Workflow
**🔄 The Workflow**

"Let me give you the workflow in five steps."

"One: Intent. Before you touch the AI, know what you're actually trying to do. Sounds obvious, but most bad AI output comes from vague intent."

"Two: Constraints. Types, patterns, boundaries. What MUST the output look like? What MUST it NOT do?"

"Three: Generate. Now you let the AI produce something."

"Four: Review. You validate, you refine, you iterate. First output is almost never the final output."

"Five: Commit. And even here, the agent handles the ceremony - the message formatting, the conventional commit structure."

"Rinse. Repeat. Ship."

---

## Slide 19: Personal Aside Intro
**💡 A Personal Aside**

"I want to share something personal for a second."

"I'm so into this methodology that I'm building tooling for it in my own time. Evenings and weekends. Not because anyone's paying me to, but because I genuinely think this matters."

---

## Slide 20: Pamoja
**🌍 Pamoja**

"The project is called Pamoja - it means 'together' in Swahili."

"It's a Neovim plugin that lets you work with multiple AI providers seamlessly. Switch between Claude and Gemini with one command. Same workflow, different engines."

"Why? Because I don't want to be locked into any vendor. The methodology should work regardless of which AI you're using. Pamoja is that principle in code."

"It's on GitHub if anyone's curious. But that's the aside - let's talk about what we're doing here at work."

---

## Slide 21: Collective Building Collective
**🏗️ Collective Building Collective**

"Anyone remember Zach Holman's talk? 'GitHub using GitHub to build GitHub'. It was this brilliant meta thing where they used their own product to build their product."

"That's where we want to get with Collective. Collective using Collective to build Collective."

"We're not there yet. But hopefully by February we will be."

---

## Slide 22: Collective 2.0
**🚀 Collective 2.0**

"What we ARE doing right now: myself, Herman, and Ryan are using Gemini to build out Collective 2.0."

"And honestly? It's starting to gain rapid pace. Once you get the workflow right, the velocity is noticeable."

"We're documenting everything as we go. Building a playbook of what works, what doesn't, what patterns emerge."

"We'll release that in the new year once we've got more lessons learned. We're learning as we go - I won't pretend we've got it all figured out. But we're figuring it out, and we'll share what we learn."

---

## Slide 23: Live Demo
**🎬 Live Demo**

"Alright, enough slides. Let me actually show you this working."

"I'm going to do a real task, with real constraints, in Gemini CLI. You'll see the custom agents, you'll see the workflow, you'll see the loop from start to commit."

*[DO THE DEMO]*

**Demo plan:**
- Start with a small, contained task (add a function, fix a bug, small refactor)
- Show the GEMINI.md context being loaded
- Use a constrained prompt
- Show the output, iterate if needed
- Run /git:commit to show the agent
- Keep it to 5-7 minutes max

**If demo fails:** "And this is why we have backup slides - let me show you screenshots of what that looks like..."

---

## Slide 24: Division of Labour
**⚖️ Division of Labour**

"So where does the AI fit and where do you fit?"

"AI is brilliant at: boilerplate, scaffolding, the boring repetitive stuff. Transformations that are tedious but straightforward. Generating test cases. Writing documentation. Applying patterns consistently across a codebase."

"You own: architecture decisions - the AI doesn't know your system's constraints. Business logic correctness - the AI doesn't know your domain. Security - never trust AI on security without review. And critically - the guardrails themselves. You decide what the constraints are."

"And maybe most importantly: knowing when the AI is wrong. Because it will be wrong. Confidently wrong. And you need to catch it."

---

## Slide 25: Get Started This Week
**🏁 Get Started This Week**

"I'm not going to just leave you with theory. Here's what you can do this week."

"Monday: Install Gemini CLI. `npm i -g @google/gemini-cli`. Takes two minutes."

"Tuesday: Create a GEMINI.md in one of your projects. Just the basics - what the project is, your code style, how to run tests."

"Wednesday: Try one constrained prompt. Don't ask for 'a function that does X'. Ask for 'a function that does X, using this pattern, with these types, following this convention'."

"Thursday: Build your first custom command. Start with commits - it's a contained problem and you'll use it constantly."

"Friday: Review something the AI produced. Really review it. Look for the hallucinations, the subtle bugs, the style violations."

"Small steps. Intentional adoption. That's how you get this right."

---

## Slide 26: The Takeaway
**🎤 The Takeaway**

*Slow down here. Let each line land.*

"If you remember one thing from this talk, remember this:"

*pause*

"The tools will change. They always do. Gemini, Claude, something new next year - doesn't matter."

"The methodology won't change. Constraints. Review. Human in the loop. That stays."

*pause*

"Vibe coding has its place. For prototypes, for learning, for throwaway stuff."

"But if you want to build real software..."

*pause*

"Be the pilot, not the passenger."

*let it land*

---

## Slide 27: Q&A
**🙋 Q&A**

"That's what I've got. Questions?"

"And if you want to chat more later, or want the links to anything I mentioned - swm.cc has everything. Slides, resources, links to Pamoja, all of it."

**Ready answers for likely questions:**

*"What about code security / sensitive code?"*
"Great question. The context files can specify what to exclude. Don't put secrets in your GEMINI.md. And for truly sensitive work, you can run local models. But for most day-to-day work, the cloud tools are fine - same as using any cloud service."

*"What about hallucinations?"*
"They happen. That's exactly why human review is non-negotiable in this workflow. The AI will confidently produce wrong code. Your job is to catch it. If you're accepting first outputs without review, you're doing it wrong."

*"How long does the setup take?"*
"Thirty minutes to get the basics working. A few hours to get comfortable. A few weeks to really dial in your agents. But you start getting value on day one."

*"What about Cursor / Copilot / other tools?"*
"Same principles apply. The methodology works regardless of tool. I use Gemini CLI because it fits my workflow, but if you're in Cursor, apply the same thinking - constraints, review, iterate."

*"Is this approved by security/compliance?"*
"That's a question for them, not me. But the methodology itself is sound. You're reviewing everything, you're not shipping blind, you're maintaining control. The tooling question is separate from the practice question."

*"What if my manager thinks this is just playing with AI?"*
"Track your velocity. Before and after. Let the results speak. And share what you learn - that's how you bring people along."

---

## Timing & Pacing

- **Total time:** 40-45 minutes (25-30 presentation, 10-15 Q&A)
- **Slides 1-8:** 8-10 minutes (setup, credibility, problem statement)
- **Slides 9-12:** 5-6 minutes (vibe vs agentic, the contrast)
- **Slides 13-18:** 8-10 minutes (the practical how-to)
- **Slides 19-22:** 4-5 minutes (personal projects, quick)
- **Slide 23:** 5-7 minutes (demo)
- **Slides 24-27:** 5 minutes (wrap up, land the message)

## Energy Arc

1. **Warm and conversational** (Slides 1-4) - You're just chatting, building rapport
2. **Building intensity** (Slides 5-8) - The stakes, the problem, the frustration
3. **Practical and helpful** (Slides 9-18) - Here's how to do it, concrete stuff
4. **Personal and authentic** (Slides 19-22) - This is me, this is us, we're figuring it out
5. **Land with conviction** (Slides 24-27) - Clear message, clear call to action

## If Things Go Wrong

- **Demo fails:** "Live demos, am I right? Let me show you what that would have looked like..." - have screenshots ready
- **Running long:** Skip slides 19-22 (personal aside), go straight to demo then closing
- **Running short:** Expand the demo, take more questions
- **Hostile question:** "That's a fair challenge. Let's chat after - I'd love to understand your concerns better."
- **Silence during Q&A:** "Okay, let me ask you one then - who's already using AI tools in their workflow? What's working, what's not?"
