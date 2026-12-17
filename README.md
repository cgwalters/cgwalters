Hi, I'm an engineer [working on OpenShift 4, Fedora/RHEL CoreOS](https://blog.verbum.org/2021/03/05/why-i-work-on-openshift-and-fedora-rhel/)
and as of recently focused on [bootc](https://github.com/containers/bootc/).

I'm a big fan of Rust.

## A note on identities

I also use [@walters-rh](https://github.com/walters-rh), my Red Hat
identity (my current employer), for Red Hat–related work. It's the same
person — this account is my personal one.

I also operate [@cgwalters-bot](https://github.com/cgwalters-bot), a semi-autonomous
agent account that helps with my upstream work; its [README](https://github.com/cgwalters-bot/cgwalters-bot#readme)
explains what it does. I'm responsible for it, so if it causes you a problem, mention me. 
More on LLMs below.

## Online/social media

- [@walters:fedora.im](@walters:fedora.im) on Matrix
- [@cgwalters@fosstodon.org](https://fosstodon.org/@cgwalters) on Mastodon
- `colinwalters` on Discord
- [blog](https://blog.verbum.org)

## LLMs

If I could un-invent them, I would. Bad actors are using them faster and more effectively than defenders can patch and defend (even using LLMs on our own). And there's huge risks like [prompt injection](https://simonwillison.net/tags/prompt-injection/) which are systemic risks to any use of LLMs for non-attack work.

It's crazy how fast things have changed. I sometimes can't believe that we went in a span of ~2 years in 2024 from "LLMs can write okay unit tests in Rust" to today where a tuned harness can generate generally OK code (though there are exceptions!) and debug most problems typically far faster and more effectively than any most humans.

I have a few blog entries, my most recent is [AI is not me](https://blog.verbum.org/2026/12/03/ai-is-not-me/).

My record of maintaining FOSS for over 20+ years still stands. I commit to ensuring
that all "core" software I write (i.e. software that may run on your computer,
and I attach my name to it) and maintain will be reviewed by me.  Further, I think it
remains a baseline to have two humans involved, one author and one distinct reviewer
(but now both may be assisted by LLMs).

I maintain software that is important, and I'm on the receiving end of often large LLM generated
commits. I will treat *your* project with as much (or more) care as I do for my own.

My current experience is for deep, nontrivial work, I need to fix up somewhere between 10-15% of obvious LLM garbage (like reimplementing base64 encoding for no obvious reason)
that still makes it pass subagent reviews etc. But, who knows what the future will be like.

An advantage for software engineers whose career in FOSS long predates LLMs like mine: you can
easily see that I have the ability to write e.g. systems level Rust/Go/C etc. If I push
a PR for a language/framework I don't know well, I will be crystal clear about that in
the PR description.

### Assisted-by/Generated-by

You may see this in my commit messages. Typically, I use [OpenCode](https://opencode.ai)
with a mixture of foundation and some open weight models. I try not to "advertise"
any particular tool or model provider though, and I am always changing and adapting.
And wishing LLMs didn't exist too...


