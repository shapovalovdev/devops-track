# Why Things Are Built This Way — Foundations for Pack 05

Alerts should arrive only when a human needs to act. If an alert fires and the engineer does nothing, it is noise that leads to alert fatigue. This is why a modern SRE does not alert on disk or CPU load but on the burn rate of the error budget (SLO burn rate), because that directly reflects what users are suffering.
