# Troubleshooting

## Reading a LabVIEW VI fails with "The export took longer than 120 s and was stopped"

**Why:** to read a VI's contents, Second Brain has LabVIEW export it, and allows that export 120 s by default. Large or top-level VIs (for example a launcher or main VI) can take longer, because LabVIEW loads their whole hierarchy first. An earlier `in_progress` answer ("Still extracting after 60 s") is normal; only `failed` needs fixing.

**Fix:** raise the limit, in seconds.

1. Open **PowerShell** and run:

   ```powershell
   setx GENVI_CLI_TIMEOUT_SECONDS 300
   ```

2. Quit Second Brain completely, including from the system tray, and start it again.
3. Retry the same request in your AI agent (Claude Code, GitHub Copilot, Cursor and so on). It may answer `in_progress` a few times while the export runs; then the VI export succeeds and the agent works as expected. After that, the same VI returns at once.

**Still failing?** Open the VI in LabVIEW. If it searches for missing files or shows a dialog, fix that first; a longer limit will not help.
