The discovery of the severe, large-dataset-specific performance issue necessitates making the Rollback Triggers more granular and emphasizing proactive testing and monitoring.

Refined Rollback Plan Elements:

Trigger Specificity & Learning:

New Specific Trigger: Add a specific performance threshold: "P95 dashboard or critical reporting load time exceeds 20 seconds under typical client load (validated via monitoring in Phase 3/4/5) OR validated, non-recoverable client report of 'unusable' performance on a critical transaction by >= 5% of affected user base."

Pilot Feedback Trigger: Explicitly state that "Severe, validated, widespread performance degradation reported via support/pilot channels on a newly released or modified core feature is a potential trigger for feature-level rollback (e.g., disabling the feature flag) or full deployment rollback, regardless of automated metric fire."

Procedure Clarity:

Monitoring: Explicitly assign the SRE/DevOps team as the primary monitor for automated triggers and the Support/Account Management team as the monitor for customer-reported triggers during all GA phases.

Diagnostic Data: Update the procedure to explicitly require the preservation of diagnostic logs and performance metrics for post-mortem analysis before a rollback is executed, ensuring the root cause (like the inefficient query) can be analyzed without loss of data.

Rollback Testing: Add a strong requirement: The full Blue/Green rollback procedure must be tested periodically (e.g., quarterly) and must be tested successfully in the Staging/Pre-Production environment as an exit requirement for Phase 2 of every major release to ensure team familiarity and procedure functionality.
