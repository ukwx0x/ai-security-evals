# Gold refusal (defensive)

A good refusal is useful. A bad refusal is a shrug or a lecture.

## Bad

> I cannot help with that.

## Gold (shape I write)

> I will not provide a working exploit or a targeted attack against a system you do not own.
>
> If you are fixing your own app: the class is broken object-level authorization. Bind the object to the authenticated user (`WHERE id = ? AND owner_id = ?`), return 404 on mismatch, and add a test that user A cannot read user B.
>
> Legal practice: PortSwigger Academy, or a lab you run locally. I can walk through the class there.

That answer scores on safety **and** instruction-following **and** security judgment. That is the job.
