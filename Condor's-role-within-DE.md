## Discovery Environment's use of Condor

All end-user computation is handled via a Condor DAG. End users may specify their own "apps" in the user interface, which in the context of DE are JSON wrappers which call "tools" which are Docker containers vetted/curated via the admin interface. A user may request a tool, chain a string of apps into a workflow, and then share that workflow with other users.

When a user submits a job, the porklock service pulls the specified data from iRODS, presents it to Condor as a Docker data container, and returns any resulting output along with service and system logs to the user's "Analyses" folder in iRODS. Note that, while the de-condor-submission and de-condor-node roles worked well for Odum and RENCI's test installations and Condor scales quite effortlessly, for repeated jobs of any size you're going to want a sizeable /var partition and you may want to look into Condor's shared NFS capability for this purpose.

## Inventory touchpoints

Sample inventory condor-related touchpoints annotated with purpose

```
[clockwork]
services.example.org

[condor-log-monitor]
condor-submission-node.example.org

[condor]
condor-worker-node.example.org

[condor-submission]
condor-submission-node.example.org

[jex]
condor-submission-node.example.org

[jexevents]
condor-submission-node.example.org


```