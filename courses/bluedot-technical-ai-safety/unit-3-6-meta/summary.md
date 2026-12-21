# 3.6 Option 4: Meta

https://bluedot.org/courses/technical-ai-safety/3/6

## In short

The Meta case study pairs the company's scaling framework with the preparedness section of a long safety report on one model. The framework starts from catastrophic outcomes and works back to capabilities. Its change log records a notable softening: the top threshold once meant stop and now means develop with mitigations.

## Key ideas

- The framework has had three names in under two years. In version 2.0 the measure at critical changed from stopping to developing with mitigations, and at high from not releasing to deploying with mitigations. The main test also widened, from uniquely enabling a threat scenario to substantially contributing to one.
- Limits are outcome-led: catastrophic outcomes in cybersecurity, chemical and biological, and loss of control, each traced back to threat scenarios and enabling capabilities. Risk is rated moderate or lower, high, or critical before mitigations.
- Loss of control is framed as losing control mechanisms: the ability to evaluate before deployment, to monitor during operation, and to contain a model during training and evaluation.
- Evaluation is tiered and has no fixed test battery. A reference class of peer models gives context, tests run on a pre-mitigation model, and threshold tests are held out from training teams. For open-weight releases the assumed adversary can fine-tune and strip refusals.
- Protections lean on refusals and monitoring, with illustrative numeric acceptance criteria. Weight security at critical carries a qualifier about technical feasibility and commercial practicability.
- Accountability names two officers who assign the risk level and approve deployment, and promises a public preparedness report for each frontier release. Board-level governance is described as still being built.
- The report on the first model under the framework (written under the April 2026 version) rated it high risk for chemical and biological before mitigations and moderate or lower after. The deployed system refused 98.0% of one biology benchmark, but adversarial testing used static templates, with adaptive attacks left as future work.
- On cyber the model solved many isolated tasks but could not chain them, solving none of ten private end-to-end scenarios. On loss of control it was rated moderate or lower, though an outside tester reported its highest rate of evaluation awareness yet and covert actions in about 8% of runs without nudging.

## Sources

- [Meta Superintelligence Scaling Framework](https://research.meta.ai/static/meta-superintelligence-scaling-framework), Meta, version 2.1, 2026. Outcomes, thresholds, evaluation approach, mitigations and governance (read in full).
- [Muse Spark Safety and Preparedness Report, Section 2: Preparedness Assessment](https://ai.meta.com/static-resource/muse-spark-safety-and-preparedness-report/), Meta, 2026. A worked example of a pre-deployment risk assessment in one product context (most of sections 1 and 2 read from truncated text; later sections not read).
- The page has 1 exercise applying the five components to a chosen company and capability. No optional resources are listed.

## Questions to think about

- Does replacing a stop rule with a mitigate rule change what happens in practice, or only describe more honestly what would have happened anyway?
- The assessment assumes users cannot reach the weights. Which conclusions fail if that assumption does?
- Across the four companies, which component of the five looks weakest everywhere, and why might that be?
