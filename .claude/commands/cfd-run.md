Arguments: <case-name>

1. Read cases/<case-name>.yaml and validate it against schemas/cfd-case.schema.json.
2. Generate an AeroSandbox Python script for the run and save it to runs/<timestamp>/<case-name>.py.
3. Execute the script inside the ~/dev/sim venv: `cd ~/dev/sim && uv run python runs/<timestamp>/<case-name>.py`
4. Save all output plots and the CSV to runs/<timestamp>/.
5. Write a markdown summary to runs/<timestamp>/SUMMARY.md covering: geometry, conditions, key results (Cl, Cd, L/D at design point), and any warnings.
6. Log the run to ~/dev/sim.db (table: runs).
