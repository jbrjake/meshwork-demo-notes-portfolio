`notes history <note>` lists a note's changes, newest first, so its user can see which edit won and what it replaced.

On notesync v0.1.0 that list would sort by timestamp, and the gate-rewrite report shows what that gets wrong: the phone's rewrite was made after the laptop's typo fix and carries the lower stamp, so it would list as the older change. Built today, the view would tell a user the wrong story about their own edits.

It waits on the ask for causal ordering. Done when `history_reads_in_causal_order` passes: a device with a fast clock writes, the other device syncs and then writes, and the second change lists first on both.
