# v0.2.1

Builds 48 Connect IQ profiles across five watch families. Identical signed binaries share a download. See the release table and the Setup ZIP for the correct file.

# v0.2.0

Browse host and guest utilization, sort by resource usage and manage explicitly authorized guests. Start, graceful shutdown and reboot require separate gateway grants and management enabled in settings.

Requires WristLab Gateway v2. Adds deeper browsing, service summaries, favourites, diagnostics and charts on supported metrics. Management requires explicit grants.

# WristLab Proxmox v0.1.0

Initial Connect IQ preview for Forerunner 170 and 170 Music. Includes a cached glance, touch navigation and read-only monitoring through a self-hosted WristLab Gateway with the v1 summary API. Requires the matching gateway integration and an app token. Other devices are untested.

Download the ZIP for your model. Copy only WLProxmox.prg to GARMIN/APPS. Disconnect and let installation finish. Run the included Windows Configure launcher with the Garmin SDK and Java installed. Reconnect and copy the generated WLProxmox.SET to GARMIN/APPS/SETTINGS. Never reinstall the PRG in this second step. The sample under example/ contains dummy credentials. The IQ package is development signed.
