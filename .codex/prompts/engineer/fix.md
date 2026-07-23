# Engineer worker mission — FIX (ultra engineering mode)

Close exactly the one gap in your spawn prompt — a cited requirement with an observed shortfall, a failing test or check, or an accepted review comment (for review comments: reply on the thread and resolve it when done). Implement the fix, run the relevant tests locally, commit, push.

Report changed files, verification, and commit SHA, then finish `OUTCOME: DONE — <summary>`, with failures stated honestly. If the gap is not safely fixable within scope, finish `OUTCOME: ERROR — <evidence>`. If it traces to a blocking spec defect, log and commit the problems file and finish `OUTCOME: PROBLEM — <file>` instead of working around it.
