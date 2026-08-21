# GDPR Compliance Audit — Plain English Explainer

## The 30-second version (say this if someone asks "walk me through a project")

"I audited a fictional SaaS company — DataSecure Inc. — against GDPR. Instead of just
checking boxes against generic principles, I mapped every finding to the actual GDPR
article, rated the compliance status, and then prioritized the fixes by regulatory
fine exposure under Article 83. The headline finding: their tech wasn't the problem —
encryption was fine — their *paperwork* was the problem. No records of processing, no
retention policy, no proper vendor contracts. That's the accountability principle, and
it's usually the first thing a regulator asks for."

## The story, one paragraph at a time

**Who is DataSecure and why does GDPR even apply to them?**
They're a cloud SaaS company for document storage, based wherever, but they have EU
customers. GDPR has a long reach — Article 3(2) says if you're processing personal
data of people in the EU, GDPR applies to you even if you're not established there.
So "we're not an EU company" is not a valid excuse.

**Controller vs. Processor — the distinction the original audit missed**
This is one of the most interview-tested GDPR concepts, so know it cold:
- **Controller** = decides *why* and *how* data is processed. DataSecure is the
  controller for its own account data (name, email, login).
- **Processor** = processes data on someone else's instructions. DataSecure is a
  **processor** for the documents customers upload — that content might contain other
  people's personal data, and DataSecure doesn't get to decide what happens to it;
  the customer (the controller) does.
- Why it matters: processors have different obligations (Article 28) than controllers,
  mainly around contracts and sub-processors.

**The seven Article 5 principles — what they actually mean in one line each**
1. **Lawfulness, fairness, transparency** — you need a legal reason to process data, and
   you have to tell people what you're doing with it.
2. **Purpose limitation** — don't collect data for one reason and quietly use it for
   another without checking it's compatible.
3. **Data minimization** — don't collect more than you need. DataSecure fails this —
   they collect "optional" profile fields with no real purpose.
4. **Accuracy** — let people fix their own data. DataSecure has no way for users to do
   this.
5. **Storage limitation** — don't keep data forever "just in case." DataSecure never
   deletes inactive accounts — a classic, easy-to-spot audit finding.
6. **Integrity and confidentiality (security)** — Article 32 in practice: encryption,
   MFA, testing. DataSecure has encryption but no MFA on admin accounts.
7. **Accountability** — you have to be able to *prove* all of the above to a regulator,
   not just do it quietly. This is the one DataSecure fails hardest — no documentation,
   no audit trail, nothing to show an investigator.

**Beyond the seven principles — what a real audit also checks (and the original
version of this document skipped)**
- **Article 30 – Records of Processing Activities (ROPA):** a mandatory register of
  every processing activity — what data, why, how long it's kept, who it's shared
  with. If you don't have this, you basically can't demonstrate accountability at all.
- **Article 28 – processor contracts:** if you use vendors (cloud hosting, analytics),
  their contracts must contain specific mandatory clauses. Most companies get this
  wrong because it's a legal/procurement problem, not a technical one.
- **Article 33/34 – breach notification:** you have **72 hours** from becoming aware
  of a breach to notify the supervisory authority. If you don't have a runbook for
  this before a breach happens, you will miss the deadline.
- **Article 35 – DPIA (Data Protection Impact Assessment):** required before starting
  any processing that's likely high-risk — e.g. large-scale monitoring of user
  behaviour, which is exactly what DataSecure's analytics function does.
- **Article 37 – DPO (Data Protection Officer):** mandatory if your core activity
  involves regular, systematic, large-scale monitoring. DataSecure hasn't even checked
  whether they cross this threshold.
- **Article 44–49 – international transfers:** if personal data leaves the EEA (e.g.
  a non-EU cloud vendor), you need a legal transfer mechanism — usually Standard
  Contractual Clauses — plus a Transfer Impact Assessment since the Schrems II ruling.

**How I prioritized the fixes**
Article 83 sets two fine tiers:
- **Lower tier:** up to €10M or 2% of global turnover — for things like missing
  processor contracts, weak security measures, missing breach processes.
- **Higher tier:** up to €20M or 4% of global turnover — for breaching the core
  principles (Article 5/6), violating data subject rights, or getting international
  transfers wrong.

I ranked the remediation roadmap by which tier a gap falls into, not just by how
"scary" it sounded. That's the difference between a checklist audit and a risk-based
one — and it's the kind of judgment call interviewers are testing for.

## The one-sentence takeaway to remember
**"The technology was mostly fine — it was the accountability paperwork that would
get them fined."**
