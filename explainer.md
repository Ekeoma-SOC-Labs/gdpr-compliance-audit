# GDPR Compliance Audit — Plain English Explainer (The Real Process)

## The 30-second version

"I know GDPR audits at two levels. There's the desk-review version I did for this
portfolio project — reading a source document and mapping findings to articles. And
there's the real version, which is a seven-step process: scope it, go find out what
data actually exists by talking to people, build the register everything else gets
checked against, gather real evidence instead of trusting claims, rate every gap
against the specific article it breaches, prioritize by fine exposure, and then track
every fix to closure. The portfolio project demonstrates step 5 well. In a real job
I'd be doing all seven."

## The seven steps, one paragraph each

**1. Engagement & Scoping**
Before you touch anything, you agree the boundaries — which systems, which business
units, which data flows are actually in scope. This comes out of a kickoff conversation
with whoever sponsored the audit (a DPO, Legal, a manager), and they'll tell you *why*
it's happening: a routine annual check, a new product launch, a regulator inquiry, or a
customer asking for due diligence before signing a contract. Get this written down and
signed off before you start — undefined scope is how audits run three weeks over.

**2. Stakeholder Mapping & Data Discovery**
You can't audit what you don't know exists. This means interviews — engineering (what
does the system actually collect?), marketing (what's the analytics and cookie setup?),
HR (employee data), procurement (who are the vendors/processors?). In a real audit this
is workshops and follow-up emails over days or weeks, not one document review. This is
also the stage where you'd pull a live export of admin accounts to check MFA yourself,
instead of taking someone's word for it.

**3. Build or Validate the ROPA**
The Records of Processing Activities register (Article 30) is either already there and
you're checking it against reality, or it doesn't exist and building it *becomes* the
first real deliverable of the audit. Every processing activity, its legal basis, its
retention period, who it's shared with — logged here. Everything else in the audit gets
checked against this document.

**4. Evidence Gathering & Control Testing**
This is the step a desk review skips entirely — and the one that separates a real audit
from a portfolio exercise. You don't ask "do you have MFA?" and write down the answer.
You ask for a screenshot or a system export proving it's actually turned on. You don't
ask "do you delete inactive accounts?" — you sample real accounts and check whether that
actually happened on schedule. Auditors call this the difference between *inquiry*
evidence (someone told you) and *corroborating* evidence (you verified it yourself).
Regulators only care about the second kind.

**5. Gap Analysis Against Legal Requirements**
Map every control against the specific GDPR article it has to satisfy, rate it
Compliant / Partial / Non-Compliant, and write down exactly what evidence backs that
rating. In a real audit, every single rating traces back to something gathered in Step
4 — not a plausible-sounding assumption. This is the step my DataSecure portfolio
project actually demonstrates.

**6. Risk Rating & Fine Exposure Mapping**
Prioritize gaps by combining likelihood (how probable is this gap causing harm or
getting noticed) with regulatory exposure (which Article 83 fine tier applies — the
lower tier caps at €10M/2% of turnover for organizational failures, the higher tier
caps at €20M/4% for breaches of core principles or data subject rights). A real audit
also weighs business context no article captures — a gap touching EU customers directly
gets treated differently than the same gap buried in an internal admin tool.

**7. Report, Remediation Roadmap & Follow-Up Tracking**
The written report is the start, not the finish. A real GRC function tracks every
remediation item to closure — in a platform like ServiceNow IRM, or a risk register —
with an owner and a deadline per finding. The audit isn't done when the report lands in
someone's inbox. It's done when the last Critical/High item is closed and re-verified.

## Where the portfolio project sits in this picture

The DataSecure audit compressed Steps 4 through 7 into a single desk-based exercise,
because there was no real company to interview or system to test. That's an honest
limitation, not a flaw to hide. If an interviewer asks how I gathered evidence, the
accurate answer is: "this was a desk exercise on a hypothetical company — in a live
engagement I'd validate every rating against real evidence the way Step 4 describes,
rather than working from a document alone." That answer signals I know the difference,
which most junior candidates don't.

One direct connection worth naming: Step 7 — tracking remediation to closure with
owners and deadlines — is exactly what my ServiceNow IRM project demonstrated hands-on,
through its control lifecycle (Draft → Attest → Review → Monitor). The two projects
show different halves of the same real job.

## The one-sentence takeaway to remember
**"A real GDPR audit is seven steps of finding out what's true and proving it — the
gap analysis table is just the step in the middle."**
