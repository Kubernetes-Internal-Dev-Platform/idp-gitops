# Desired state

What should be running, one file per service and environment: `services/NAME/ENVIRONMENT.json`.
The platform writes these files and Argo CD applies them. To change something, use the platform,
because a change made here by hand is replaced by the next deployment.
