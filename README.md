# NSE6_FAZ_AD-7.6-Study-Guide-FortiAnalyzer-7.6-Labs-and-Practice-Questions
A branch firewall appears in the inventory, yet its activity is missing from the weekly report. Where would you begin? Follow that question through a FortiAnalyzer lab and you will touch every domain in the Fortinet NSE 6 - FortiAnalyzer 7.6 Administrator exam.

Keep a private lab notebook alongside your CertQuestionsBank [NSE6_FAZ_AD-7.6 practice questions](https://www.certquestionsbank.com/NSE6_FAZ_AD-7.6.html). For every explanation you review, add one observation that would help you recognize the issue on a live console.

## Build a study map from the four domains

The English exam allows 65 minutes for 35–40 questions. Pearson provides a score report with a pass or fail result. Fortinet recommends six months to a year of practical experience. Use FortiAnalyzer 7.6 and FortiOS 7.6 as your reference versions when checking lab behavior.

- **Initial configuration, 25%–35%.** Document operating mode, network settings, Fabric roles and storage choices.
- **Device management, 10%–20%.** Follow registration, authorization and communication for one log source.
- **Logs and reports management, 15%–25%.** Trace a known event through storage, analysis and reporting.
- **Administration, 30%–40%.** Verify administrator access, domain membership, quotas and backups.

These ranges describe the published blueprint. A task can appear under more than one heading. For instance, setting up an administrative domain (ADOM) gives you a starting point for later exercises involving device moves and reports.

## Reproduce the branch case in a lab

Use an authorized training environment and choose a FortiGate whose activity you can identify easily. Record its serial number, expected ADOM and the time shown by both systems. Give the exercise a short name so you can find your notes again.

Create a small amount of ordinary traffic that your lab policy is configured to log. Confirm that the FortiGate produced the expected record. Capture the timestamp and one distinguishing field. If you begin with a record you can recognize, each subsequent check has a clear target.

Open the corresponding device view on FortiAnalyzer. Confirm that the serial number matches your notes and examine communication status. Look for the event within a narrow window around the recorded time. Widen the window if the device clocks differ. Write down the earliest stage where the evidence stops matching your expectation.

## Turn observations into practice questions

**Question one.** The firewall appears under another ADOM. Would generating additional traffic fix the analyst’s view?

First establish where the firewall belongs and which domains the analyst is authorized to access. Additional activity cannot resolve a mismatch between the selected domain and the device assignment. In a lab, compare the view from each permitted context and document the difference.

**Question two.** The analyst finds the event in a log search, but the weekly chart remains empty. Which details would you compare?

Check the chart criteria, selected devices and reporting interval against the known record. A chart summarizing blocked activity can legitimately omit an allowed connection. Identify the field that determines inclusion before investigating caching or delivery.

**Question three.** A colleague offers a system configuration backup as evidence that last month’s logs are recoverable. What else do you need?

Ask for records of the log backup and its coverage dates. A configuration backup supports recovery of settings. Verifying historical log availability requires evidence about the records themselves. Include both recovery goals in your notes.

## Keep the evidence useful

A short Markdown file per lab works well in a private repository. Use headings for the expected result, observed result, explanation and next test. Keep customer identifiers, credentials and raw production logs out of the repository. Synthetic examples are sufficient for this exercise.

For a useful second pass, have another learner read only the expected and observed results. Ask them to choose a next test and explain what each possible outcome would mean. If they cannot tell which device or interval you examined, improve your notes while the details are fresh.

## Six checks for the final week

- Explain the difference between collection and analysis in your lab topology.
- Describe how you would confirm normal HA synchronization and identify a storage issue.
- Walk through device authorization and an approved change of ADOM.
- Trace an event from the source through a report filter.
- Distinguish external administrator validation from the permissions granted after login.
- Complete a mixed practice session and revisit every answer you guessed correctly.

Use the last session to tackle a case from a different starting point. Begin with a working report and predict which records will disappear when you narrow its scope. Then compare your prediction with the output. This reversal is particularly valuable for network and security analysts who spend much of their day explaining unexpected results to colleagues.

Try one more change before closing the notebook. Give a study partner the same event with the timestamp converted to another time zone. Ask them to locate the correct reporting interval and explain how they converted the time. A technically sound search can miss a record when two people interpret midnight differently. Add the time zone to your original evidence and repeat the search to confirm the result.

Return to CertQuestionsBank with your weakest lab observation in mind. Select a related question and describe what you would expect to see on the console before reading the explanation.
