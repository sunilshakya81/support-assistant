# Build log
## <date> · <rung> · <decision point>
Decision:      what I decided, in one line
Why:           the reason, with a number if I have one
I rejected:    the other option, and why not
Still unsure:  anything I want to come back to

## 2026-12-18 · V0 · parsing the raw exports into conversations
Decision:      Use the provided environment/conversations.jsonl as the conversations file. My own parse (docs/v0/conversations.jsonl) is only the first attempt.
Why:           My parse matched 300 of 300 links, but `question` was wrong in 242 of 300 (similarity < 0.6). I kept the customer's raw first message (email) or first long sentence (calls) instead of the actual customer problem. Another 82 `solved` values differed, mostly mine null where the reference says true (53) or false (18).
I rejected:    Parsing with rules only. Rules handled quoting, signatures, threads across days and Slack markup well, but they cannot tell the customer's problem from chatter, greetings and pasted error text. A model summary step, or the provided file, is needed for `question`.
Still unsure: How the reference decides `solved` for threads that end on a staff message (61 of mine), and what `reply` should contain (mine: every staff message, reference: only the answering passages).
