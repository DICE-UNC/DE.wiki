## Discovery Environment makes use of Docker in three primary ways:
1. Long-running internal services (UI, notifications, metadata indexing)
1. Configuration management (via data containers)
1. End-user job execution (called via Condor DAG)

Note that the DE group_var file contains a docker.version setting, but it's only used internally for QA.