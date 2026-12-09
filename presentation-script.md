# How I work with AI agents

Speaker script for [the HTML slides](index.html). Allow about six minutes for the talk and another two to three minutes for the demo.

## 1. How I work with AI agents

I work in a restricted environment. The only AI tool I have is Copilot in VS Code, and I manually approve its tool requests. So the question for me was, how do I make AI useful in my daily work while keeping responsibility for the result?

Here’s the workflow I use, from the first conversation about an idea to the evidence I review before calling it done.

## 2. What the workflow produces

I use several of Matt Pocock’s skills. A skill is a reusable set of instructions that tells the agent how to handle a specific task.

What makes the workflow manageable is that each step produces something I can inspect. Exploration gives me a set of decisions. The specification turns those decisions into a brief. Build and review produce a change and a list of findings. Local checks give me evidence. Then I can explain the result to someone who hasn’t followed the work.

## 3. We challenge the idea before coding

I start by asking the agent to question me. With `grill-me`, I ask it to probe the idea and surface assumptions I might have missed. For a larger effort that won’t fit in one session, I use `wayfinder` to map out the decisions.

Before I commit to a plan, I sometimes give it to a different model or a fresh chat and ask for the strongest argument against it. One question I like is, “What would have to be true for this change to make the user’s job harder?” I then decide which objections should change the plan.

## 4. The brief carries the decisions forward

Once we’ve worked through the idea, I use `to-spec` to turn the conversation into a written brief. It says what the user should be able to do and how we’ll verify it.

I also ask the agent to write down its assumptions, the defaults it picked, and what it treated as out of scope. Those choices are easy to miss in a long conversation. I review them before handing the brief to a fresh chat.

## 5. Build and review in separate chats

I open a fresh chat with a smaller model and give it the spec. The `implement` skill delegates pieces of the work to helper agents.

When the change is ready, I open another fresh chat for `code-review`. That reviewer gets the brief, the changes, and the test results. I ask it to look for missed requirements and ways the change could break existing behavior.

Starting fresh helps keep earlier discussion from crowding out the task. The brief carries the decisions the new chat needs.

## 6. The team runs the same checks locally

We don’t have access to GitHub Actions workflows, so we run our automated quality checks locally and share the procedure across the team.

That means a teammate can run the same checks on the same version. I ask the agent for the exact commands it ran, the terminal output, and whether each command succeeded. If a required check was skipped, I want to see that before I approve the work.

## 7. What I need before I call it done

I define “done” before the work starts. For a change to a form, for example, I might ask for the exact tests to run, a screenshot of the success screen, and a Playwright browser test that verifies what happens when someone enters invalid information.

The screenshot shows what the user sees. The browser test checks what the user can do. I compare that evidence with the brief and decide whether the work is ready. Approving a tool request earlier in the process is a separate decision from signing off on the result.

## 8. Four checks with clear pass rules

Here are four additional checks we can pick from, depending on the change.

For a bug fix, the same test should fail before the fix and pass after it. For a change we’re ready to sign off, we can rerun the required checks on the exact version under review. We can also check that the agent stayed within the agreed files and flag any new software dependencies for approval. Finally, we can scan for accidentally included credentials, such as passwords or API keys.

I choose the checks up front so the reviewer knows what evidence to expect.

## 9. The demo follows the evidence

Let me show you what this looks like in practice.

*Switch to your artifacts. When possible, follow one change through the workflow.*

- **Exploration** - “Here’s the question that changed how I thought about the request.”
- **Specification** - “Here’s where that decision appears in the brief, and here’s how I said we’d verify it.”
- **Implementation and review** - “Here’s what the agent built, what the fresh reviewer spotted, and how we handled it.”
- **Local checks** - “Here’s the exact command and its result. A teammate can rerun it.”
- **HTML summary** - “I use `answer-me-with-html` when the conclusion is complex. This page gives the reader the conclusion, a visual that helps explain it, and the evidence they need to make a decision.”

*Return to the deck.*

## 10. How a team can try it

If you want to try this with your team, pick one small change with a result you can see. Agree on what counts as done, ask for evidence another person can check, and name who will sign off. That gives you a concrete way to judge whether the workflow is helping.
