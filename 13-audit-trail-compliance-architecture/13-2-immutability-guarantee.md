### 13.2 Immutability Guarantee

The audit log is stored in a dedicated append-only table in PostgreSQL with no application-level UPDATE or DELETE permissions on that table. Row-level triggers prevent modification of existing rows. The database role used by the application has INSERT-only permissions on the audit log table.

Periodic integrity checks run a hash chain verification across the audit log, similar to blockchain-style tamper detection — each event record includes a hash of the previous event record in the chain for that document. Any tampering with historical records breaks the chain.
