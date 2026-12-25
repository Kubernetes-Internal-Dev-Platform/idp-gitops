# Desired state

What should be running, one file per service and environment: `services/NAME/ENVIRONMENT.json`.
The alerts that follow from the objectives of a service are in `rules/`.
Approved exceptions from policies are in `exceptions/`.
The platform writes these files and Argo CD applies them. To change something, use the platform,
because a change made here by hand is replaced by the next deployment.
