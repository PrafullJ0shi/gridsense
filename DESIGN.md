# Design (draft)

**Problem.** A state load dispatch centre plans each day on a forecast. Utilities also lose money
to meter tampering and faults that nobody has time to inspect one by one.

**User.** A load-dispatch analyst and a distribution-company inspector.

**Plan.** Two parts in one small web product: (1) hourly demand for tomorrow with a prediction
interval, scored against a naive baseline; (2) a ranked list of meters to inspect, each with a
plain reason. Public data only.

**Non-goals.** No claim of production accuracy; no live utility data; nothing is paid.

Status: written before any code. See the proposal PDF in docs/proposal/.
