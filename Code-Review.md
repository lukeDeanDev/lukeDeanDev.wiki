# The importance of healthy code reviews

Having healthy code reviews as a standard part of your development cycle is the most important thing you can do for the quality of your software.

When we think of "quality," we usually think of "tests," but healthy code review can have a bigger impact on long-term quality than any amount of testing.

# Fruits of healthy code reviews

* **Bad ideas spotted early, before they become problems** - We can all write insecure, untestable, unstable, or unmaintainable code that seems to work right until it's in the field.  Then it's too late to turn back.  Healthy code review can prevent this.

* **Shared knowledge** - Code reviews are learning opportunities for everyone involved - reviewers and reviewees.  Everyone has experience and ideas to share.  Healthy code reviews give everyone knowledge they can use today and in the future.

* **Stronger team** - When we review one another's code, we share ideas.  We copy patterns from one another.  We establish "best practices" or at least "team practices."  Do this long enough, and we become comfortable maintaining one another's code.  We learn each other's strengths and weaknesses and how best to support one another.  A strong supportive team is important when things go wrong.

# How to have healthy code reviews

Healthy code review works toward the fruits I listed above.  If your code reviews aren't doing that - if you're just "checking a box" - then you're missing out.

At its most basic level, code review is communication.  Anything we can do to improve communication can make code reviews healthier.  Some ideas are:

* **Build respect** - This is a fundamental requirement.  If you don't respect the other person, it's very hard to give or take advice or criticism.  Trying to have code review between parties who don't respect one another will only make the relationship worse.  Sit down together and have a beer, share pictures of your pets or kids, or find some other way to connect on a human level before you even think about delving into sensitive activities like judging one another's work.

* **Build trust** - Once you have respect, work on trust.  Specifically, trust that everyone involved in the code review has good intentions and good baseline values when it comes to software development ("quality matters," "code should be maintainable," "code should be testable," "our users deserve respect," etc.).  If that's not clear, work on that first before anything else.  After you trust intentions and values, move on to trusting domain expertise and advice while keeping in mind that no one is infallible and we all can improve.

* **Set expectations** - When you submit something for review, what kind of feedback are you looking for?  Do you expect the reviewer to run and test your code?  Are you just looking for validation of your approach?  Talk about that.  When you perform a review, do you tell the reviewee exactly what you looked at, thought about, or tested?  Are you giving them false confidence because they think you looked at more than you actually did?  Try to be clear!

* **Have the right attitude** - _Attitude is everything._  The older I get, the more I understand this.  It's true for healthy code review just like it's true for everything else we set out to do in life.  Good religion teaches us to be mindful of our attitudes - of the reasons we do what we do.  When we remember what's truly important, we set our hearts and attitudes right.  Then it's easier to do the right thing and to do it better.  Outcomes are guided by circumstances and attitudes.  We can't always change our circumstances, but we can change our attitudes.

That last point is so important that all the rest of my advice will be about attitude.

You can build "pull request templates."  You can mandate checklists for things that reviewers and reviewees have to do.  You can make "team agreements."  These are tools.  I personally don't find much value in templates and checklists.  They're either so general that they're not useful, or they're so specific that they contain lots of things that often don't apply.  Worst of all, they tend to drag my attitude toward "_the point of this code review is just to check a box_" because I'm literally checking boxes.  This is the wrong attitude.

Submitting work for review requires a different attitude than reviewing.  It's a different mindset.  This is a big reason why I need time to switch between reading and writing code.

# Attitudes for reviewing code

## _The author wants to do a good job, and I want that too._

This is fundamental, especially if you're teammates.  If you can't say this, stop now.

Everything you say should be tempered with empathy, just as you'd want if the roles were reversed.

Instead of making accusations, ask questions.

Assume the best intentions.

Be kind.

## _The author respects my opinion, wants my advice, and deserves my honest criticism._

If you can't believe this, that's a barrier that's going to limit how effective this process can be, and the team needs to work on this.

Act as if this were true, even if it's not.  Maybe you'll earn some respect.  Maybe you'll look silly.  Maybe they'll stop asking you for reviews.  In any event, you'll have done your best.

## _I have valuable feedback to give._

Even if you have no domain knowledge, even if the code is written in a language you don't know, you are still a software engineer and you have the capacity for critical thinking.  You can see patterns.  You can follow patterns.  You can spot when someone has broken a pattern.  When you see that, point it out and question it.  If it was intentional, the author can explain the reason for it and maybe you'll learn something.  If it was unintentional, then you prevented them from shipping a bug.

You can spot mistakes that the automation and other reviewers might miss.

If you have expertise in an area you are reviewing, then your feedback is especially valuable.  Take this opportunity to teach good habits.  Don't be shy about giving advice.  Reference similar code that solves similar problems, and critique the differences between that and the author's code.  You might persuade the author to adopt preexisting patterns.  You might see ways to improve preexisting patterns.

## _Anything that isn't obvious deserves documentation._

Different teams have different standards about this, but the bottom line is that the author needs to provide enough documentation for you to be able to review the code.  The author also needs to provide enough permanent documentation for someone in the future to maintain the code.

As someone who didn't write the code, you have a valuable perspective on what is and isn't obvious.

## _I deserve to understand this code._

Don't go overboard with this one if you're outside of your domain, but generally I believe this is a productive attitude.

If you can't understand the code, that's a potential problem, especially if you might end up maintaining it someday.  The author won't know that it's confusing unless you say something.  Point out the parts that confuse you.  Maybe they can reorganize it or add comments to make things plainer.  Maybe you'll learn something or make it easier for someone else to learn.

A question I always ask myself is, "If I inherited this code someday, could I own it?"  It's a dark and frightening thought, but it helps me see what I need to learn and what I need to question or criticize.

## _Naming is important._

Coders make up names all day long: file names, variable names, database table names, function names...  Good names make code readable and understandable for generations to come.  Really good names can sell a product.  Bad names lead to misunderstandings and bugs.  Misspelled names are an embarrassment to all of us.

The linter and the automated tests can't tell the author if their names are good or bad.  We can't write adequate rules for describing what is and isn't a good name.  Only you can make this judgement.  The opinions of people with special domain knowledge should carry a lot of weight when it comes to naming, but if newcomers can't make sense of the names, the domain is in trouble.

(Aside: One of the big reasons I prefer functional programming over procedural programming is that there's usually less naming required.)

## _The author's approach should make sense._

If you are a domain expert, everyone will expect you to evaluate and comment on the author's approach.

If you are not a domain expert, this is an opportunity to learn.

Do you understand what the author is trying to do?  Do you have the big picture?  Will their approach work?  Are there better ways to do the same thing?  Have they appropriately composed the solution (the right number of modules)?  Software is an art where there are many legitimate ways to solve a problem.  Are you okay with the one the author has chosen?

## _This should fit in._

Conformance of style is good because it helps the team spot abnormalities and maintain one another's code, even if members don't always like the common style.  It's hard to be a team member if you can't agree to a common style.

Is the author violating coding standards?  Point that out.  It's probably an oversight.  Maybe the coding standards need better documentation or the linter needs improving.  Automation doesn't catch everything.  Maybe the author forgot to run the automated checks.  Maybe the author is breaking convention for a good reason.  In that case, it should be documented inline.

Innovation is wonderful and worth encouraging.  If the author has made something that can be reused, praise that.  If they've made something that could be reused with a bit of reworking, point that out.  Maybe it's worth the time to do that now.

On the other hand, if the author has neglected to reuse something that already existed, did they have a good reason for that?  Maybe they didn't know about a common utility.  Maybe the common utility is flawed and needs improvement.

This is a good opportunity for conversation even if it doesn't immediately lead to anything.

## _Good work deserves praise._

While review should be conducted with a critical mindset, don't forget to point out the things you like.  This helps the team.

## _My review deserves documentation._

Say what you looked at, what you thought about, what you considered, and what you tested.  This will let the author and other reviewers know what they can have more confidence about and what areas may need additional review.

# Attitudes for submitting code for review

## _I am imperfect.  My code is imperfect.  My communication skills are imperfect._

Believe these things.  They're true.

## _I am asking for a favor._

Your teammates have their own projects that they need to work on.  They're sacrificing finishing their own projects to help you finish yours.

Make this easy for them.

Be patient.

Be appreciative.

## _The reviewer's time is valuable._

Waste a computer's time before you waste a human's time - in the 21st century, the computer's time is cheaper.  Run the linter.  Run the type-checker.  Run the automated tests.  (Write the automated tests!)  Find as many dumb mistakes as you can before you ask another person for review.  This will free their mind to look for the big difficult problems that the automation can't help you find.  That's the feedback you want.

## _Designs deserve review before code does._

Understand the problem.  Do some research.  Figure out which tools you'd use to solve it.  Decide how you'd break the solution down into testable maintainable pieces.  Then go have a talk with domain experts.  If you need to write code to find out if the idea is feasible, go do that, but as soon as you can, take your design to the domain experts and get their feedback.  They may like your idea.  They may be able to point you to better tools, better patterns, or preexisting solutions too.  Either way, you've done your homework, and you've saved everybody some time by getting buy-in on the idea before you implement it.

Every organization does this differently.  The old "waterfall" method of software engineering mandates formal steps for reviewing requirements and designs before implementation begins.  Modern "agile" methods are less formal about it.  It can be part of "grooming" a "story" before "work" begins.  Still, if you're not getting expert answers to "Am I solving the right problem?" and "Am I solving it the right way?" before you write a lot of code, you're likely wasting a lot of time.

Dropping a code review for a brand new solution on a domain expert when you haven't talked to them about the design beforehand can put them in the awkward position of having to tell you that the whole idea is wrong _after_ you've done the work.  Nobody likes that.

## _Changes should be the right size._

Small code changes take less time and effort to review than large code changes.  However, small changes with no context can prevent the reviewer from seeing the big picture.  Domain experts need to understand the big picture when they review code, else they can't give "big picture" advice.  Domain experts also tend to be busy people who don't have time for huge code reviews.  It's a balancing act.

If you submit a large change, be prepared to be patient.

## _Documentation is important._

When you know you're doing something in code that might be misunderstood, use inline comments right there.

When you're introducing a nontrivial new module, stick a README into the module right next to the code and make it part of the code review.

When you submit the code for review, reference any tickets, work items, or wiki articles that justify, explain, or set expectations for what you're doing, why you're doing it, and when it needs to be completed.

## _Reviewers don't know what I want._

You know where the risky parts of your code are.  You know what you want feedback about.  Guide the reviewers toward what you're concerned about.  Use tags, descriptive headers, titles, or whatever your group's convention is.

If you're looking for early feedback on unfinished code, make that clear.  Mark the submission as a "draft" and include a header that asks for specific feedback on the things you're concerned about.  This practice is especially useful for naming, choosing tools, and getting feedback on your overall approach.

Publicly review your own code.  Annotate the important parts.  If you copied something, annotate where you copied it from.  If you know it will need future work, throw TODO comments on it.  Draw attention to the parts where you lack confidence.  Call out domain experts by name in your annotations if you want their specific feedback.

## _Feedback is a gift._

If you're lucky, reviewers will give feedback.  Ultimately, however, it's your name on the project, your deadline, and your customer.  If something's wrong, you will be expected to fix it.  You're not usually beholden to act on any feedback you get unless it comes from a security officer or someone of similar standing, but you owe it to every reviewer to respond to their feedback in some fashion.  Feedback is a gift that deserves acknowledgement whether it's accepted or not.

Try to be objective about the feedback you get.  You've spent hours writing this code and you're very close to it.  Maybe it's hard for you to see just how confusing the names are or how unintuitive the flow is.  This is part of why you need reviews in the first place.

# Conclusion

Before submitting work for review and before sitting down to perform a review, take a breath and make sure your attitudes are in order.  You can't always catch all the bugs, but you can always learn something, teach something, and make your team stronger.  As your relationship with the team improves, it will be easier to give and take feedback.  Quality will improve and happiness will increase.