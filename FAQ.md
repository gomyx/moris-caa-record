# moris-caa-record FAQ

Frequently asked questions about moris-caa-record, the TypeScript helper for caa record on DNS records, with short direct answers.

**Does moris-caa-record modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one record at a time where the format allows, so memory stays roughly flat.

**Why only caa record?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

