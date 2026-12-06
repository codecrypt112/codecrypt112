# The Joy of Not Knowing the Answer

*Vikash V · December 2026*

There's a particular kind of excitement that comes with working on a problem you don't know how to solve.

Not the excitement of having a great idea or seeing something work for the first time. Something a little different.

It's the feeling of sitting in front of a problem, knowing that you haven't figured it out yet, but being genuinely curious about what it would take to get there.

That's where a lot of my recent work has been taking me.

We've been working on image occlusion reconstruction. The idea sounds simple when you explain it: take an image, identify something that is hiding part of it, and reconstruct what should be behind it.

But the moment you start looking closely, the problem becomes much more interesting.

What information is actually available in the image? What can we recover from the visible pixels? Where does the geometry suggest a continuation? How do we distinguish something that can be reconstructed from something we're simply guessing?

And perhaps the most important question: how do we do all of this without asking an AI model to invent what it thinks belongs there?

We've tried different approaches. Some looked promising on paper but didn't hold up when tested. Some worked in controlled examples and struggled with real images. There were moments when we thought we had found a direction, only to discover that the underlying assumption wasn't strong enough.

And that's okay.

Actually, I've started appreciating that part of the process.

There's something valuable about finding out that an idea doesn't work before building an entire system around it. It forces you to understand why. It makes you question the assumptions you were initially comfortable with. It pushes you to look at the problem from a different angle.

I used to think research was mostly about finding something new.

Now I think a significant part of it is learning to be honest about what you don't know.

You can't just make an approach look convincing with a few successful examples. You have to ask whether the result is repeatable, whether the mathematics supports it, whether the experiment actually measures what you think it measures, and whether the solution survives outside the examples you originally designed it for.

That mindset changes how you build things.

You become less interested in making something look impressive and more interested in understanding whether it is actually correct.

And honestly, I find that exciting.

We're not just trying to make an image look complete. We're trying to understand the boundaries of what can be recovered from visual evidence. There's a difference between reconstructing information supported by the image and fabricating information that was never there.

That distinction has led us into some interesting directions. Geometry, image boundaries, gradients, spatial relationships, mathematical constraints. Things that initially seemed like separate pieces are beginning to feel like parts of a much larger problem.

I won't pretend we've solved it. We haven't. There are still questions we need to answer, approaches we need to validate, and plenty of room to be wrong.

But that's no longer something I find discouraging.

I think one of the best things about working on difficult problems is that they make you better at asking questions. You start noticing details you would have ignored before. You become more careful with claims. You learn to appreciate a small, verified improvement more than a big result that you cannot explain.

And every failed experiment leaves you with a little more information than you had before.

Maybe that's what I enjoy most about this kind of work.

You start with a question. You make an assumption. You build something to test it. The result disagrees with you. So you go back, rethink it, and try to understand what you missed.

Repeat.

Somewhere in that process, you become a little better at the problem. And, without really noticing, a little better at thinking too.

I don't know exactly where this research will lead. I don't know which direction will eventually hold up or what the final solution will look like.

But I do know that I want to keep exploring it.

Because not every meaningful day in research ends with a breakthrough. Sometimes, the achievement is discovering that something you believed yesterday isn't true today.

And that's progress too.

For someone who loves building things, I think there's something special about learning to slow down, question the obvious, and understand a problem before trying to conquer it.

There are still so many things I don't know.

For once, that feels less like a limitation and more like an invitation.
