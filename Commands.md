# Overview

If you've read the wiki page for [Subsystems](https://github.com/Carbonauts/FRC-2015/wiki/Subsystems), then you know that Subsystems act as an interface between physical robot objects and the Commands that make them work.  Each Command has its own lifecycle which consists of: initialize(), which runs a single time when a command is first launched or relaunched; execute(), which runs in a continuous loop for the duration of the command's life; and end() which is called one time when the command finishes or is terminated.  Each command has a method isFinished() that acts as a hook for flagging when the command has finished its routine.  It is called immediately after each time execute() runs to check if the command has signaled to be finished.  Typically, commands should keep a member boolean such as 'finished' that stays false while the command is not done but is set to true when the command detects that it should be finished.  When isFinished() returns true, the command framework will automatically call end() and remove the command from execution.

Now let's take a look at some commands used by the Carbonauts.

## Operator Commands