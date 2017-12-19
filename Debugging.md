# What is Debugging?

Simply, it's removing errors from an application. To programmers, debugging is an approach to failing applications. The basic stages of debugging are:

* Error discovery
* Error investigation
* Test the solution

## Reading Errors

This is the hardest part. When you first see an error, you may first react with a cringe, then a little terror ...and then completely fail to really read what it says. It's as though the computer has given you a message in a language foreign to you.

Control yourself. Don't do this.

Repeat this to yourself: "Errors are my (our) fault, I can fix this." Say it 10 times! This is the unmitigated truth. You or the author of the code have done something wrong. And since you built the application, you can most certainly fix it. Remembering this will remind you that the error is NOT above your skill level to fix. It's at *exactly* your skill level.

Next, read the error. *Really, really read it*, like it's an ancient text imbued with powerful meaning, telling you everything you need to know. When you do this you'll find there are 2 main parts of an error no matter what language it is:

* The error message itself
* A trace

The error message my say `SyntaxError: unexpected '.'`. The trace, however, shows every script executed up to that point, giving you a trail of evidence to find out where the last line of code was run and thus, what section of the code is bugged.

Before you Google anything, sit with the error for 5 minutes, thinking about what it could *possible* mean. Study the stack trace, look for problems. 75% of the time, you should be able to spot the problem.

Or think of it this way: if you find yourself Googling every error that pops up, you're doing it wrong. 

There's not usually more than a dozen Error types in any given language -- and of those there are probably 3 that you see all the time. Getting the same error over and over just makes you good at squashing that particular bug.

__Good Reading__
* https://raygun.com/blog/catching-common-javascript-errors-with-raygun/

__Practice__
https://github.com/SF-WDI-LABS/debug-drills
https://github.com/SF-WDI-LABS/debugging-challenges
