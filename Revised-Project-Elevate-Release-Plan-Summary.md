Release Scope

Decision: Modify Scope for GA (Option 2). We will proceed with the original General Availability (GA) timeline (Phase 3 onwards) for the three stable features but will change how the Power BI Dashboard feature is released.

Power BI Dashboard Feature Handling:

Action: The Real-time Power BI Dashboards feature will be disabled entirely for all users at GA via a feature flag.

Rationale: Releasing a feature known to have severe performance issues on large datasets, particularly for large enterprise clients in finance/manufacturing, is a critical failure point for a company known for stability. Disabling it ensures a stable GA for the ready features, manages risk, and prevents immediate negative customer experience.

Plan: The patch will be developed, tested, and deployed in a new, dedicated post-GA phase before the feature is enabled globally via the flag.

Scope for Phase 3 (NA GA) and Phase 4 (EMEA GA):

Enhanced Teams Integration (Full Release)

AI Risk Assessment (Copilot) (Full Release)

Fluent UI Overhaul (Full Release)

Real-time Power BI Dashboards (Disabled via Feature Flag)