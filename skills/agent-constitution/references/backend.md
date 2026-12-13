# Whose work could change?

- If two identical requests arrive together, do they represent one intention or two? What evidence lets the service tell?
- If the write succeeds but the response is lost, what will the caller see on retry? Which effects could happen twice?
- While a draft was being prepared, someone edited the same record. Whose change would be lost on save? Where can we still detect the conflict?
- If a different client calls the service directly, where are the actor, resource and action checked? What could an error or log reveal?
- What could become inconsistent if work stops halfway? Could an older client, a cache or an index keep showing data someone can no longer access?
- When background work peaks, what happens to the person waiting for a response? Which measurement would justify adding complexity?
