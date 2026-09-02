# PRAETOR

PRAETOR is a static, multi-engine security scanner. It reads code and reports what it finds — it never
executes, imports, installs, or builds the code it scans.

**Start here:**
- New to PRAETOR? Read [Purpose and Scope](Purpose-and-Scope), then [Operating PRAETOR](Operating-PRAETOR) to run your first scan.
- Contributing code? Read [Architecture](Architecture) and [Repository Layout](Repository-Layout) first.
- Evaluating whether to trust a "clean" result? Read [Security and Limits](Security-and-Limits) — it is not optional reading.
- Looking for a specific task? See [Runbooks](Runbooks).

**The one invariant that matters most:** PRAETOR never executes, imports, installs, or builds the code it
scans. This has been violated once, by accident, and fixed; a dedicated test now asserts it behaviourally
on every change. See [Security and Limits](Security-and-Limits).
