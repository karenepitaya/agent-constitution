# What would recovery actually restore?

- What current, read-only evidence identifies the target, version, owner and dependencies? Could a seemingly idle volume be someone else's recovery copy?
- Which actions and environments are already authorized? What is the smallest scope that achieves the goal? If access fails, what boundary might be working as intended?
- What would users notice first if this went wrong? Which signal would make us pause, and which would show that service has recovered?
- Can we undo this change without undoing work others did afterward? Which data, permissions or external effects would survive a rollback? What is irreversible?
- Could a command, screenshot or log disclose a secret? If exposure is suspected, how can we contain it and warn the owner without repeating the value?
- How will we verify the running version and affected behavior? What temporary access, data or resources will remain, and who owns them?
