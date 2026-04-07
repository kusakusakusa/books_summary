# Refactoring: Ruby Edition

"You may be tempted to make the fewest possible changes to the program; after all, it works fine. Remember the old engineering adage: "if it ain't broke, don't fix it." The program may not be broken, but it does hurt. It is making your life more difficult because you find it hard to make the changes your users want. This is where refactoring comes in.
Tip
When you find you have to add a feature to a program, and the program's code is not structured in a convenient way to add the feature, first refactor the program to make it easy to add the feature, then add the feature.
The First Step in Refactoring
Whenever I do refactoring, the first step is always the same. I need to build a solid set of tests for that section of code. The tests are essential because even though I follow refactorings structured to avoid most of the opportunities for introducing bugs, I'm still human and still make mistakes. Thus I need solid tests."
"As we do the refactoring, we will lean on the tests. I'm going to rely on the tests to tell me whether I introduce a bug. It is essential for refactoring that you have good tests. It's worth spending the time to build the tests, because the tests give you the security you need to change the program later."
"Before you start refactoring, check that you have a solid suite of tests. These tests must be self-checking."
"Refactoring changes the programs in small steps. If you make a mistake, it is easy to find the bug."
"Is renaming worth the effort? Absolutely. Good code should communicate what it is doing clearly, and variable names are a key to clear code."
"Any fool can write code that a computer can understand. Good programmers write code that humans can understand.
Code that communicates its purpose is very important. I often refactor just when I'm reading some code. That way as I gain understanding about the program, I embed that understanding into the code for later so I don't forget what I learned."
"Any fool can write code that a computer can understand. Good programmers write code that humans can understand.
Code that communicates its purpose is very important. I often refactor just when I'm reading some code. That way as I gain understanding about the program, I embed that understanding into the code for later so I don't forget what I learned."
"Extract Method, Move Method, and Replace Type Code with State/Strategy."
"The most important lesson from this example is the rhythm of refactoring: test, small change, test, small change, test, small change."
"hats. When you use refactoring to develop software, you divide your time between two distinct activities: adding function and refactoring."
"As you develop software, you probably find yourself swapping hats frequently. You start by trying to add a new function, and you realize this would be much easier if the code were structured differently."
"This understandability works another way, too. I use refactoring to help me understand unfamiliar code. When I look at unfamiliar code, I have to try to understand what it does. I look at a couple of lines and say to myself, oh yes, that's what this bit of code is doing. With refactoring I don't stop at the mental note. I actually change the code to better reflect my understanding, and then I test that understanding by rerunning the code to see if it still works."
"Here's a guideline Don Roberts gave me: The first time you do something, you just do it. The second time you do something similar, you wince at the duplication, but you do the duplicate thing anyway. The third time you do something similar, you refactor.
Tip
Three strikes and you refactor."
"The most common time to refactor is when I want to add a new feature to some software. Often the first reason to refactor here is to help me understand some code I need to modify."
"Programs have two kinds of value: What they can do for you today and what they can do for you tomorrow."
"I know enough to do today's work. I don't know enough to do tomorrow's. But if I only work for today, I won't be able to work tomorrow at all."
"Now you can do today's work. Tomorrow, some of your understanding as of today will seem naive, so you'll change that, too.
What makes programs hard to work with? I can think of four things:
- Programs that are hard to read are hard to modify.
- Programs that have duplicated logic are hard to modify.
- Programs that require additional behavior that requires you to change running code are hard to modify.
- Programs with complex conditional logic are hard to modify."
"In short, if a refactoring changes a published interface, you have to retain both the old interface and the new one, at least until your users have had a chance to react to the change."
"Don't publish interfaces prematurely. Modify your code ownership policies to smooth refactoring."
"A compromise route is to refactor a large piece of software into components with strong encapsulation. Then you can make a refactor-versus-rebuild decision for one component at a time. Perform Extract Class and Move Method on coherent pieces of behavior. If the behavior is not tested, write tests for it."
"Another time you should avoid refactoring is when you are close to a deadline."
"it. If you can't prove to the business and the project manager that a refactoring is worth doing, you might be refactoring for academic purposes."
"refactoring can be an alternative to up-front design. In this scenario you don't do any design at all. You just code the first approach that comes into your head, get it working, and then refactor it into shape. Actually, this approach can work. I've seen people do this and come out with a well-designed piece of software. Those who support extreme programming [Beck, XP] often are portrayed as advocating this approach."
"Refactoring certainly will make software go more slowly, but it also makes the software more amenable to performance tuning. The secret to fast software, in all but hard real-time contexts, is to write tunable software first and then to tune it for sufficient speed."
"is time budgeting, used often in hard real-time systems. In this situation, as you decompose the design you give each component a budget for resources—time and footprint. That component must not exceed its budget, although a mechanism for exchanging budgeted times is allowed."
"With this approach every programmer, all the time, does whatever he or she can to keep performance high. This is a common approach and has intuitive attraction, but it does not work very well. Changes that improve performance usually make the program harder to work with. This slows development. This would be a cost worth paying if the resulting software were quicker, but usually it is not."
"The interesting thing about performance is that if you analyze most programs, you find that they waste most of their time in a small fraction of the code. If you optimize all the code equally, you end up with 90 percent of the optimizations wasted, because you are optimizing code that isn't run much."
"performance improvement takes advantage of this 90 percent statistic. In this approach you build your program in a well-factored manner without paying attention to performance until you begin a performance optimization stage, usually fairly late in development."
"ways. First, it gives you time to spend on performance tuning. Because you have well-factored code, you can add function more quickly."
"a well-factored program you have finer granularity for your performance analysis."
"The object programs that live best and longest are those with short methods."
"The net effect is that you should be much more aggressive about decomposing methods."
"whenever we feel the need to comment something, we write a method instead."
"whenever we feel the need to comment something, we write a method instead."
"If you have five hundred-line methods with a lot of duplicate code, you may be able to turn them into five ten-line methods with another ten two-line methods extracted from the original."
"you look at a class and say, "Well, I will have to change these three methods every time I get a new database; I have to change these four methods every time there is a new financial instrument," you likely have a situation in which two objects are better than one."
"There is a point of diminishing returns with testing, and there is the danger that by trying to write too many tests, you become discouraged and end up not writing any."
"Don't let the fear that testing can't catch all bugs stop you from writing the tests that will catch most bugs."
"At work I usually take larger steps than some of the baby steps described, but if I run into a bug, I back out the step and take the smaller steps. The steps include a number of references to special cases. The steps thus also function as a checklist; I often forget these things myself."
"Comments often identify pieces of a method that can be extracted. Additionally, the comment itself can be a potential name for the extracted method."
