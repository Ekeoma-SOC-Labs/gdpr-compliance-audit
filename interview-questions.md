# GDPR Compliance Audit — Practice Interview Questions

## Project walkthrough questions

**Q1: Walk me through this project.**
A: I audited a hypothetical SaaS company against GDPR, but instead of just scoring
generic principles, I mapped every finding to a specific article, rated it
Compliant/Partial/Non-Compliant, and then prioritized remediation using the two fine
tiers under Article 83 — so the roadmap reflects actual regulatory exposure, not just
gut-feel severity.

**Q2: What was the single biggest finding, and why?**
A: No Records of Processing Activities (Article 30) and no retention/erasure policy
(Article 5(1)(e)/17). The company had reasonable technical controls — encryption was
in place — but couldn't demonstrate compliance on paper. Accountability (Article 5(2))
is the principle regulators check first, because without documentation you can't prove
any of the other six principles are actually being followed.

**Q3: Why does GDPR apply to a company that isn't based in the EU?**
A: Article 3(2) — the extraterritorial scope provision. If you're offering goods or
services to people in the EU, or monitoring their behaviour, GDPR applies to that
processing regardless of where your company is incorporated.

## Concept-check questions

**Q4: What's the difference between a controller and a processor, and why does it
matter?**
A: A controller decides the purposes and means of processing; a processor acts only
on the controller's instructions. It matters because obligations differ — processors
have Article 28 contractual duties and can't repurpose data on their own initiative,
while controllers carry the primary compliance burden, including Article 30 ROPA and
Article 13/14 transparency duties.

**Q5: What has to be in a processor contract under Article 28(3)?**
A: At minimum: the subject matter and duration of processing, the nature and purpose,
the type of personal data and categories of data subjects, the controller's rights and
obligations, and clauses covering confidentiality, security (Art. 32), sub-processor
authorization, assistance with data subject rights, breach notification back to the
controller, deletion/return of data at contract end, and audit rights.

**Q6: What's a DPIA and when is it required?**
A: A Data Protection Impact Assessment — a structured risk assessment done *before*
starting processing that's likely to result in high risk to individuals. Article
35(3) gives examples: large-scale systematic monitoring of a publicly accessible area,
large-scale processing of special category data, or systematic and extensive profiling
with legal or similarly significant effects.

**Q7: When is a Data Protection Officer mandatory?**
A: Article 37(1): public authorities; controllers/processors whose core activities
involve regular and systematic monitoring of data subjects on a large scale; or whose
core activities involve large-scale processing of special category data or criminal
conviction data.

**Q8: What's the breach notification timeline, and does every breach need to be
reported?**
A: 72 hours to the supervisory authority from becoming aware of the breach (Article
33), unless the breach is unlikely to result in a risk to individuals' rights and
freedoms. Article 34 additionally requires notifying the affected individuals directly
if the breach is likely to result in a *high* risk to them.

**Q9: What legal bases exist under Article 6, and which ones are commonly confused?**
A: Consent, contract, legal obligation, vital interests, public task, and legitimate
interests. The most commonly confused pair is consent vs. legitimate interests —
legitimate interests requires a documented balancing test (a Legitimate Interest
Assessment) weighing the business need against the individual's rights, and it can be
overridden if the processing is unexpected or intrusive to the data subject.

**Q10: What are Standard Contractual Clauses and when are they needed?**
A: SCCs are a European Commission-approved transfer mechanism used to legally justify
moving personal data to a country without an adequacy decision — for example, most
transfers to non-EEA cloud vendors. Since the 2020 Schrems II ruling, using SCCs alone
isn't enough — you also need a Transfer Impact Assessment confirming the destination
country's laws don't undermine the protections the SCCs promise.

## Scenario / judgment questions

**Q11: The company says "we encrypt everything, so we're secure." How do you respond?**
A: Encryption addresses confidentiality under Article 32(1)(a), but Article 32 also
requires resilience, availability, and a process to regularly test and evaluate the
effectiveness of technical measures. Encryption alone doesn't cover things like
account takeover (no MFA) or the ability to recover from an incident — "secure" has to
be evaluated against the full 32(1) checklist, not one control.

**Q12: If you had to fix only three things in 30 days, what would you pick and why?**
A: I'd prioritize by Article 83 fine tier and how foundational the gap is to everything
else: (1) stand up a minimal ROPA — because you can't triage anything else without
knowing what data you actually process; (2) draft a breach-notification runbook —
because the 72-hour clock doesn't wait for you to build one during an incident; (3)
re-paper the highest-risk vendor contract (the cloud host) with Article 28(3) clauses,
since that's a fixed, well-understood legal task with a clear deadline once flagged.

**Q13: How would you explain "risk-based prioritization" to a non-technical
stakeholder who wants everything fixed at once?**
A: I'd frame it in terms they already use for budget decisions: not all gaps carry the
same fine exposure or the same likelihood of being the thing a regulator or a
complaint surfaces first. Article 83 literally splits violations into two fine tiers,
so I'd show them that ranking directly — it turns "everything is urgent" into "these
three items are capped at 4% of global turnover if left alone, these are capped at 2%."
