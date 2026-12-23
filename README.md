![MJ FDE, Forward Deployed Engineering. Know what is ready to ship, what failed and what still needs proof. 100 controls.](assets/banner-navy.svg)

<p align="center">
<a href="https://github.com/MJ-Tech-Nexus/mj-fde/raw/refs/heads/main/dist/mj-fde.zip"><img src="assets/button-download-navy.svg" height="39" alt="Download the skill"></a>&nbsp;
<a href="#see-it-block-a-release"><img src="assets/button-demo-navy.svg" height="39" alt="Try the demo"></a>&nbsp;
<a href="#install"><img src="assets/button-install-navy.svg" height="39" alt="Install guide"></a>
</p>

MJ FDE reviews the evidence behind an AI release and tells you whether it meets the criteria your team agreed. It lists every open item with its owner, runs offline and needs only Python 3.10 or later.

<p align="center"><img src="assets/divider-navy.svg" width="100%" alt=""></p>

## Three possible decisions

![Scoped pass: every selected check passed with valid evidence. Incomplete: evidence or an approved exclusion is missing. Blocked: at least one check failed, so fix it and measure again.](assets/outcomes-navy.svg)

Every decision states its coverage, such as "Scoped pass, 11 of 100 controls reviewed". It never authorizes a deployment. That decision stays with your team.

## How a review works

![Five steps. Draft: name owners and targets. Exclude: approve what is left out. Lock: freeze it before measuring. Measure: collect fresh evidence. Decide: pass, fix or prove.](assets/journey-navy.svg)

Your assistant can guide you through every step. To run it yourself, open the commands below.

<details>
<summary><strong>Commands, report files and exit codes</strong></summary>

```sh
python scripts/assure.py full --out draft-01
python scripts/assure.py lock --policy draft-01/policy.json --approver "NAME" --out draft-01/lock.json
python scripts/assure.py audit --policy draft-01/policy.json --evidence draft-01/evidence.json --lock draft-01/lock.json --out review-01
```

Complete `policy.json` before the second command and `evidence.json` before the third. From the second review onward, add `--previous` with the last `report.json`. The draft lists what you still need to fill in. The evidence guide in the ZIP, `references/enterprise.md`, explains every field. Run the commands from the extracted `mj-fde` folder, or ask your assistant to run the review for you.

| File in `review-01` | Use it to |
|:--|:--|
| `report.html` | Read and share the decision |
| `actions.json` | Follow up on open items |
| `report.json` | Keep the full record, including the policy fingerprint |

Exit codes are 0 for a scoped pass, 1 for blocked, 2 for incomplete, and 3 for invalid input or an output error. Work in a private folder and keep customer records out of public version control.

</details>

<p align="center"><img src="assets/divider-navy.svg" width="100%" alt=""></p>

## What protects the decision

| If someone tries to | MJ FDE will |
|:--|:--|
| Change the policy or the lock file | Stop the audit |
| Reuse a metric measured before the lock date | Ignore it and return Incomplete |
| Drop a control without approval | Return Incomplete |
| Exclude one of the ten core controls | Refuse to lock the policy |
| Drop a control that failed last time | Stay Blocked when you supply the previous report |
| Approve a policy for controls they own | Refuse to lock the policy |
| Pass on a handful of samples | Ask for more, such as 20 for latency or 1,000 for a 0% error target |
| Use expired evidence | Return Incomplete |
| Let old evidence count for too long | Limit it to 90 days for critical controls and 365 for standard |
| Review their own work under the same name | Ask for a separate reviewer |

> [!IMPORTANT]
> MJ FDE trusts the names and source references you enter. It can't prove who approved a policy, authenticate a document or certify compliance. Someone who controls every file can rebuild an unsigned lock. For customer releases, sign the lock as the evidence guide explains and keep policies where a second person must approve changes.

Of the 100 controls, six compare a measurement with your target, three evaluate submitted test results and one calculates net benefit. For the other 90, a reviewer records whether the evidence meets the requirement.

## See it block a release

![The retail demo. Response time is 310 ms against a 250 ms limit and fails. Error rate is 1% against 2% and passes. Cost per success is 4 rupees against 5 and passes. The release is blocked.](assets/demo-navy.svg)

A team is about to launch a checkout update. The error rate and cost look good, but customers may wait too long. With the skill installed, ask:

> $mj-fde Run the retail simulation. Show the failed control, its owner and the evidence required for a retest.

Or run `python scripts/assure.py retail --out retail-01` and open `retail-01/demo/report.html`. **Blocked** is the correct result, because response time (control 13.02) is 60 ms over its limit. All demo data is synthetic.

<p align="center"><img src="assets/divider-navy.svg" width="100%" alt=""></p>

## Install

Download the [skill ZIP](https://github.com/MJ-Tech-Nexus/mj-fde/raw/refs/heads/main/dist/mj-fde.zip). What you can upload depends on your account and workspace settings.

<details>
<summary><strong>ChatGPT</strong></summary>

1. Download `mj-fde.zip` and leave it compressed.
2. Open **Skills > Add > Upload from your computer**.
3. Select the ZIP, review the scan and enable MJ FDE.

[ChatGPT Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

</details>

<details>
<summary><strong>Claude</strong></summary>

1. Enable **Code execution and file creation** in Settings if your workspace permits it.
2. Open **Skills** under Customize or Explore. Select **+ > Create skill > Upload a skill**.
3. Upload `mj-fde.zip` and enable MJ FDE.

[Claude Skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

</details>

<details>
<summary><strong>Gemini</strong></summary>

1. Extract `mj-fde.zip` and make a copy of the inner `mj-fde` folder. Keep `SKILL.md` at its root, with `scripts/` and `references/` intact. Leave `assets/` and `agents/` out of the copy.
2. On a computer, open **Customize > Skills > Create > Upload** and select the folder.
3. Review the files and select **Upload**. If the uploader rejects an extension, check the supported file list in the guide.

If Python is unavailable, treat Gemini's answers as advisory and run the review in a terminal.

[Gemini skill transfer guide](https://support.google.com/gemini/answer/18977944)

</details>

<details>
<summary><strong>Codex or terminal</strong></summary>

You need Python 3.10 or later. Extract `mj-fde.zip` into `~/.agents/skills`, so that `SKILL.md` sits in `~/.agents/skills/mj-fde`. For a single project, use that project's `.agents/skills` folder instead.

</details>

### Check the installation

Paste this into a new conversation:

```text
Use the installed MJ FDE skill. Run both self-tests and the retail simulation
with synthetic data. Report the commands, exit codes, decision, failed control
and exclusions from report.json. If you cannot run Python, say so and stop.
```

Expect both self-tests to exit 0. The retail demo should report Blocked, with 2 passes, 1 failure and 97 controls out of scope.

### Upgrade from an earlier version

- Upload the new ZIP again wherever you installed the skill. For a terminal install, delete the old `mj-fde` folder before extracting the new one.
- `assure.py audit` now requires `--lock`. Update any script that calls it.
- Policies need an approved exclusion for each control left out. Ten core controls can't be excluded.
- Locks made before this version must be made again, and metric evidence needs an exact time with its time zone.
- `run.py audit` is now an advisory checklist and never clears a release.

<p align="center"><img src="assets/divider-navy.svg" width="100%" alt=""></p>

## The 100 controls

![100 checks across 17 areas, from customer discovery to operational handover.](assets/controls-navy.svg)

Open an area to see its checks and an example of each. The IDs match your reports. If a payment was posted twice, for example, start with **08.03** for duplicate requests, then **08.05** for reconciliation.

<details>
<summary><strong>01. Customer discovery</strong> (6)</summary>

Agree on the problem, who owns it and what success means.

| ID | Check | Example use |
|:--|:--|:--|
| 01.01 | Problem confirmed | Confirm where invoices get stuck |
| 01.02 | Process owner assigned | Name the manager who can approve a process change |
| 01.03 | Users interviewed | Interview the people who clear exceptions |
| 01.04 | Baseline measured | Record current processing time per invoice |
| 01.05 | Scope signed | Agree which business units the pilot covers |
| 01.06 | Acceptance criteria agreed | Define the maximum acceptable posting error rate |

</details>

<details>
<summary><strong>02. Enterprise assessment</strong> (6)</summary>

Identify the systems, data and constraints that shape delivery.

| ID | Check | Example use |
|:--|:--|:--|
| 02.01 | Applications inventoried | List the applications handling orders |
| 02.02 | Dependencies mapped | Trace which services depend on inventory updates |
| 02.03 | Data classified | Identify records containing customer details |
| 02.04 | Volume sampled | Measure peak order volume |
| 02.05 | Access reviewed | Review which roles can change orders |
| 02.06 | Constraints recorded | Record maintenance windows and system limits |

</details>

<details>
<summary><strong>03. AI feasibility</strong> (5)</summary>

Decide whether AI improves on the current approach.

| ID | Check | Example use |
|:--|:--|:--|
| 03.01 | Rules baseline tested | Run existing rules against a sample of tickets |
| 03.02 | AI uplift measured | Compare routing accuracy on the same tickets |
| 03.03 | Data sufficient | Check that rare ticket types have examples |
| 03.04 | Error tolerance agreed | Agree how many misroutes the team can accept |
| 03.05 | Fallback viable | Route uncertain cases to a staffed queue |

</details>

<details>
<summary><strong>04. Solution architecture</strong> (8)</summary>

Check whether the deployed design meets operational needs.

| ID | Check | Example use |
|:--|:--|:--|
| 04.01 | Context diagram verified | Confirm system boundaries with service owners |
| 04.02 | Interfaces specified | Specify request fields and error responses |
| 04.03 | Alternatives compared | Compare batch processing with event delivery |
| 04.04 | Decisions recorded | Document why the team chose a queue |
| 04.05 | Capacity modeled | Estimate workers needed at peak load |
| 04.06 | Failure domains mapped | Identify services affected by a queue outage |
| 04.07 | Recovery objectives agreed | Agree how quickly service must resume |
| 04.08 | Implementation matches design | Compare deployed components with the approved diagram |

</details>

<details>
<summary><strong>05. Prototype and pilot</strong> (5)</summary>

Decide whether a pilot is ready to expand.

| ID | Check | Example use |
|:--|:--|:--|
| 05.01 | Happy path demonstrated | Demonstrate a standard refund |
| 05.02 | Edge cases replayed | Replay a partially returned order |
| 05.03 | User feedback recorded | Capture friction reported by store staff |
| 05.04 | Limitations logged | Document unsupported refund types |
| 05.05 | Pilot exit criteria met | Compare pilot results with agreed rollout criteria |

</details>

<details>
<summary><strong>06. AI engineering</strong> (7)</summary>

Check service behavior before release.

| ID | Check | Example use |
|:--|:--|:--|
| 06.01 | Request schema validated | Reject requests missing an order ID |
| 06.02 | Output schema validated | Validate the structure of model responses |
| 06.03 | Unit tests passed | Check that each calculation passes its tests |
| 06.04 | Integration suite passed | Review results across the ordering and payment services |
| 06.05 | Timeouts enforced | Stop calls that exceed the time limit |
| 06.06 | Dependencies pinned | Use the same dependency versions in every build |
| 06.07 | Errors sanitized | Keep sensitive details out of error messages |

</details>

<details>
<summary><strong>07. Agent behavior</strong> (8)</summary>

Set boundaries for actions an agent can take.

| ID | Check | Example use |
|:--|:--|:--|
| 07.01 | Tool allowlist enforced | Restrict the agent to approved tools |
| 07.02 | Approval enforced | Require review before issuing a refund |
| 07.03 | Step limit tested | Stop a repeated planning loop |
| 07.04 | State restored | Resume a paused task without losing context |
| 07.05 | Memory isolated | Prevent one conversation from reading another’s memory |
| 07.06 | Tool arguments validated | Reject an invalid refund amount |
| 07.07 | Handoff tested | Pass the case history to a human reviewer |
| 07.08 | Stop control tested | Verify an operator can halt an active run |

</details>

<details>
<summary><strong>08. Enterprise integration</strong> (6)</summary>

Make transactions reliable across connected systems.

| ID | Check | Example use |
|:--|:--|:--|
| 08.01 | Contract tests passed | Detect a changed supplier API field |
| 08.02 | Authentication verified | Confirm the service uses the intended identity |
| 08.03 | Duplicate replay safe | Replay a payment without charging twice |
| 08.04 | Retry bounded | Stop retries after the agreed limit |
| 08.05 | Reconciliation passed | Compare posted totals with the source ledger |
| 08.06 | Dead letters recoverable | Recover a failed message after correcting the error |

</details>

<details>
<summary><strong>09. Data and retrieval (RAG)</strong> (6)</summary>

Check that answers use current, permitted sources.

| ID | Check | Example use |
|:--|:--|:--|
| 09.01 | Sources authorized | Confirm permission to index internal manuals |
| 09.02 | Index refreshed | Reindex a revised policy |
| 09.03 | Retrieval target met | Measure how often the correct passage appears |
| 09.04 | Citations verified | Check that the cited passage supports the answer |
| 09.05 | Access filtering tested | Exclude documents the requester cannot access |
| 09.06 | Empty retrieval handled | Ask for clarification when no source matches |

</details>

<details>
<summary><strong>10. Cloud and DevOps</strong> (7)</summary>

Make releases repeatable and reversible.

| ID | Check | Example use |
|:--|:--|:--|
| 10.01 | Build reproducible | Rebuild the same release from source |
| 10.02 | CI checks enforced | Confirm a failed test prevents promotion |
| 10.03 | Infrastructure versioned | Trace an infrastructure change to a revision |
| 10.04 | Environments isolated | Keep test jobs away from production data |
| 10.05 | Staging deployed | Deploy the candidate to staging |
| 10.06 | Health probe passed | Confirm the service responds after deployment |
| 10.07 | Rollback rehearsed | Restore the previous version during a rehearsal |

</details>

<details>
<summary><strong>11. Security and privacy</strong> (7)</summary>

Review access, data handling and audit records.

| ID | Check | Example use |
|:--|:--|:--|
| 11.01 | Least privilege tested | Check that a reader cannot modify records |
| 11.02 | Secrets protected | Keep credentials out of source files |
| 11.03 | Personal data masked | Mask account numbers in logs |
| 11.04 | Tenant isolation tested | Verify each customer can see only their own records |
| 11.05 | Retention enforced | Confirm expired records follow the retention policy |
| 11.06 | Audit events verified | Trace an approval to its recorded event |
| 11.07 | Untrusted input isolated | Treat uploaded document text as data |

</details>

<details>
<summary><strong>12. AI evaluation</strong> (7)</summary>

Measure quality on representative tasks and track regressions.

| ID | Check | Example use |
|:--|:--|:--|
| 12.01 | Holdout independent | Keep test examples separate from training data |
| 12.02 | Accuracy target met | Compare correct classifications with the agreed target |
| 12.03 | Unsupported claims within limit | Count claims unsupported by source material |
| 12.04 | Regression suite passed | Rerun cases that failed in earlier releases |
| 12.05 | Drift threshold configured | Set a threshold for changes in answer quality |
| 12.06 | Repeatability measured | Compare repeated answers to the same request |
| 12.07 | Human review calibrated | Check agreement between human reviewers |

</details>

<details>
<summary><strong>13. Observability</strong> (5)</summary>

Detect failures and trace them across services.

| ID | Check | Example use |
|:--|:--|:--|
| 13.01 | Trace linked | Follow a request from the API to the tool call |
| 13.02 | Latency target met | Compare p95 response time with the service target |
| 13.03 | Error rate acceptable | Calculate failed requests as a share of traffic |
| 13.04 | Alert delivered | Verify the on-call team receives a test alert |
| 13.05 | Dashboard verified | Compare dashboard figures with raw events |

</details>

<details>
<summary><strong>14. Cost management</strong> (4)</summary>

Understand the cost of a successful outcome.

| ID | Check | Example use |
|:--|:--|:--|
| 14.01 | Token usage measured | Record token use for each task |
| 14.02 | Unit cost acceptable | Divide total spend by successful transactions |
| 14.03 | Budget alerts tested | Confirm an alert fires at the budget limit |
| 14.04 | Alternatives priced | Compare model costs on the same workload |

</details>

<details>
<summary><strong>15. Incident response</strong> (5)</summary>

Check whether the team can restore service after a failure.

| ID | Check | Example use |
|:--|:--|:--|
| 15.01 | On call assigned | Name the responder for each shift |
| 15.02 | Triage rehearsed | Practice prioritizing a service interruption |
| 15.03 | Restore verified | Verify records after restoring a backup |
| 15.04 | Recovery time acceptable | Compare actual recovery time with the target |
| 15.05 | Follow up tracked | Track the fix through its retest |

</details>

<details>
<summary><strong>16. Business value</strong> (4)</summary>

Check whether the rollout delivered the expected benefit.

| ID | Check | Example use |
|:--|:--|:--|
| 16.01 | Adoption target met | Measure active users against eligible users |
| 16.02 | Cycle time improved | Compare handling times before and after rollout |
| 16.03 | Net benefit positive | Subtract operating and implementation costs from benefits |
| 16.04 | Outcome confirmed | Ask the business owner to verify reported savings |

</details>

<details>
<summary><strong>17. Operational handover</strong> (4)</summary>

Make sure the support team can operate the service.

| ID | Check | Example use |
|:--|:--|:--|
| 17.01 | Runbook exercised | Have a new operator follow the recovery guide |
| 17.02 | Support owner accepted | Confirm who owns incidents after launch |
| 17.03 | Training completed | Record completion of support training |
| 17.04 | Handover signed | Capture the receiving team’s approval |

</details>

## Industry simulations

Practice on 40 sectors, from Banking to Textiles, with five workflows each.

```sh
python scripts/industries.py --industry Banking --example --out bank-01
python scripts/industries.py --out sectors-01
```

Every workflow runs the same 12 conditions on synthetic records, which gives 2,400 checks in total. They test the decision logic, not a real system or a sector's regulations.

## License

<a href="LICENSE"><img src="assets/license-navy.svg" width="100%" alt="MIT License. You may use, change, share and sell it. Keep the copyright and license notice in every copy. Provided as is, without warranty. Copyright 2026 Manikandan J, PowerofMJ."></a>

This is a summary. The [full license text](LICENSE) is what applies.

<p align="center">Created by <strong>Manikandan J, PowerofMJ</strong></p>
