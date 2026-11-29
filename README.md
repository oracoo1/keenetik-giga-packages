# Keenetic Giga III APK repositories

This public repository serves signed firmware-specific APK indexes and packages
over GitHub Pages. Source files for the firmware build are kept separately.

A published path includes the OpenWrt version, target, kernel ABI and build ID.
Paths are append-only. Keep previously published paths available for rollback.
The deployment fails above 950,000,000 bytes. If capacity is exhausted, agree
on an archive or migration before publishing again. CI never deletes a set.
