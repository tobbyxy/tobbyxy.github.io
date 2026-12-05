# Learning Bioinformatics in 2026

![A DNA double helix that turns into lines of bioinformatics code](header_dna_to_code.png)

I've been writing about learning bioinformatics for years, and how we learn it keeps changing. Since AI took center stage, it has changed how academic institutions work and how each of us learns. It's no longer possible to dismiss the impact AI has on how we solve problems.

Think about how we used to learn. On platforms like Coursera or YouTube, you learned by adapting to however the tutor taught. Learning was one-to-many: a tutor recorded the course or wrote the book, and the student tried to work out what was going on without the privilege of a personalized explanation.

Learning with AI is different. The models are smarter and more patient than any human tutor could be. Bioinformatics is no exception: writing code was one of the first domains AI transformed, so our field felt it early.

## Code is no longer the bottleneck

AI-assisted coding has moved fast. In early 2023, we were copying and pasting code from ChatGPT into the terminal. Now AI agents can take a task from planning all the way to results.

Before, we worried about syntax and about installing tools properly. Biological software is notorious for poor documentation, and you were lucky if a program installed on the first try. We spent a lot of time on tasks we'd now consider trivial.

With AI, writing code is no longer the bottleneck. The focus is shifting toward knowing which direction is worth pursuing. Human judgment matters more than ever: checking whether the output is what you expected, steering the tool, and pulling it out when it gets stuck in a loop.

The right question always mattered. But as the models take more of the grunt work off our plates, more of our time goes into choosing that question and deciding where a project should go.

![A pile of AI-generated outputs passes through a magnifying glass labeled Judgment; only three verified outputs are kept](judgment_generated_vs_kept.png)

## The catch: learning needs friction

For all their elegance as learning partners, large language models (LLMs) have one important limitation. Learning requires friction: struggling with a problem and pulling the answer out of your own head. That friction is exactly what the models are built to remove.

Having the answer to a problem read out to you is not the same as understanding it. And because LLMs answer so quickly and so fluently, they can make you feel like an expert while hiding how much you don't know.

So the question isn't whether to use AI, but what to use it for. The tasks we choose to outsource, and the ones we refuse to, will decide which skills we have left. My own working rule is to use LLMs only for skills I'm comfortable losing. When I'm learning something new, I deliberately slow down, so I can tell whether I really understand what's going on underneath or whether it's just a facade.

It's tempting to outsource everything to AI. But learning doesn't come cheap: if you never make mistakes, how do you become an expert? When an expert outsources a task, they know what outcome to expect. A beginner doesn't. The expert has earned the right to outsource; the beginner hasn't yet.

## Making learning interactive again

Used the right way, LLMs can make learning fun again. Most learning still happens through static material: books, tutorials, blog posts. But the cost of turning something static into something interactive has dropped to almost nothing. I find this most useful when I'm working through complex material or an area of bioinformatics that's new to me.

Right now I'm learning how to call variants from viral sequences. I found a static tutorial on [calling variants from paired-end sequencing data with samtools](https://davetang.org/muse/2015/08/26/samtools-mpileup/). It's a good tutorial, but I found it hard to stay engaged just reading it. So with Claude, I built an [interactive version of the tutorial](https://claude.ai/artifact/QEkh9oNKXE1yHmq5DZV6Z1) and checked my results against the original's.

The interactive version doesn't replace the tutorial. It helps me understand it. I learn better when I can see the moving parts, and I can come at the same idea from several angles for little more than the cost of the tokens. This is one of the uses of AI I'm most excited about.

![A read pileup against a reference sequence: 7 of 9 reads covering one position carry C instead of G, marking a likely variant, while a single mismatch in one read is a likely sequencing error](pileup_variant.png)

## Taste, experts and going back to foundations

There's a lot of talk about "taste" in AI circles: your output is only as good as your input. If you don't have a solid idea of what good looks like, you will produce slop without even knowing it.

We've seen this recently in mathematics, where AI keeps making breakthroughs. In November 2026, Levent Alpöge [released](https://alpo.ge/remark.pdf) a proof of the Riemann hypothesis that he found by working with Claude. But breakthroughs like this happen when an expert is paired with the model. Without expertise built through years of trial and error in the field, they wouldn't have been possible. These experts have become good custodians and directors of the models: they know where to steer and what to avoid.

Seeing what they produce, I'm both amazed and a little worried that I'm not making enough use of the technology. My own projects aren't as ambitious as I'd like. So where do beginners develop that taste and judgment?

My answer is to go back to foundations. You can't break a rule you don't know, and you can't recognize good work if you've never learned what good feels like. A strong foundation will never go out of date, whether the tool is an LLM or whatever comes next. It's the one point I keep coming back to in these essays, and it still holds as the machines get smarter. A strong foundation is also what lets you find your own odd interests and uses for these tools, and learn through trial and error what works.

## Talking to people still matters most

Bioinformatics sits across computer science, statistics and biology, and I think the skill with the most leverage across all three is communication. I don't mean communication in the corporate sense. I mean real conversations with peers, mentors and collaborators that show you where the gaps in your knowledge are.

When I'm stuck and don't know where to go next, talking to a human expert still beats another hour with an LLM. Push a model a little deeper and you can often see it producing the most likely next answer, the way any statistical model does. Eloquence isn't the same as understanding.

There's a limit to the breakthroughs you can have alone with a model, especially when you are a beginner. Real breakthroughs and real connections in the field happen more often in person, with other people, than on a screen with a trained model. Even if machines become superintelligent, I think these human skills will only grow in value.
