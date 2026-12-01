#gh:gh_bobs-org__bob-cli It doesn't seem to me like the `bob gcal sync` command's `-F` option does what
it is supposed to. Namely, when I reschedule an event for tomorrow, that event task
should be removed from today's daily file along with the corresponding task link, but I
don't think that occurs currently. Can you help me confirm/deny my suspicion, diagnose
the true root cause, and fix the issue?

#plan %m:@xlarge