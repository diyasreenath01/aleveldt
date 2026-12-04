<section class="note-panel"><h2>Quality Control</h2><div class="note-intro"><p><strong>Quality control (QC)</strong> involves <strong>monitoring, checking, measuring and testing</strong> materials, components, equipment and products throughout production to detect defects and ensure they conform to specified standards and acceptable tolerances.</p><p><strong>QA plans for quality; QC checks whether the required quality has been achieved.</strong> QC therefore focuses on checking actual materials, components, processes and outputs.</p></div><div class="study-card"><h3>QC throughout production</h3><p>Quality control should not only happen at the end. Checks can be planned at several stages:</p><ul><li><strong>Incoming raw materials and components:</strong> check dimensions, grade/specification, condition, colour or finish where relevant before faulty material enters production.</li><li><strong>During manufacture:</strong> check critical dimensions, hole positions, joints, surface quality, machine settings and other features at appropriate stages so errors are found before more time and material are added.</li><li><strong>Prototype and pre-production checks:</strong> measure the prototype against drawings and specification, check fit and assembly, test function and safety, and identify changes before committing to larger-scale manufacture.</li><li><strong>Completed products:</strong> inspect dimensions, finish, assembly and function before products are accepted or dispatched.</li></ul><p>A <strong>tolerance</strong> is the permitted variation from a specified dimension or value. QC determines whether a component or product lies within that acceptable range.</p></div><div class="study-card"><h3>Go/no-go gauges</h3><p>A <strong>go/no-go gauge</strong> quickly checks whether a manufactured feature lies within its permitted limits. The ‘go’ part should fit and the ‘no-go’ part should not. It gives a fast pass/fail result rather than an exact measurement, making it useful when large numbers of repeated components need checking.</p></div><div class="study-card"><h3>Digital and precision measuring</h3><p><strong>Digital vernier callipers</strong> can accurately measure internal, external and depth dimensions. <strong>Micrometers</strong> are used for very precise measurements such as material thickness or shaft diameter. <strong>Laser or probe scanning</strong> can also compare manufactured components with required dimensions or digital data.</p></div><div class="study-card"><h3>Non-destructive testing</h3><p><strong>Non-destructive testing (NDT)</strong> checks a material or component for defects without damaging it. AQA examples include <strong>X-rays</strong> and <strong>ultrasound</strong>, which can reveal internal faults that may not be visible from the surface.</p></div><div class="study-card"><h3>Choosing the QC check</h3><p>The check must suit the feature being controlled. A go/no-go gauge is efficient for a repeated critical size; callipers or micrometers provide numerical measurements; visual inspection can identify finish defects; functional testing checks whether the assembled product performs as required.</p></div><div class="study-card"><h3>QA vs QC</h3><p><strong>QA is preventative:</strong> procedures and systems are planned to reduce the chance of faults occurring.<br><strong>QC is detective:</strong> materials, components and products are inspected, measured or tested to identify whether the required quality has actually been achieved.</p></div></section>


## Industrial checks: feature, method and response

<div class="table-wrap"><table><thead><tr><th>Stage</th><th>Suitable check</th><th>Why it matters / action if it fails</th></tr></thead><tbody><tr><td>Incoming timber or board</td><td>Check grade, thickness, moisture content and visible defects against the specification.</td><td>Unsuitable stock can warp or produce weak joints; isolate or reject it before machining.</td></tr><tr><td>Incoming metal</td><td>Check alloy/grade documentation, dimensions and condition; use a specified hardness or tensile test on samples where required.</td><td>The correct shape alone does not prove the required material performance.</td></tr><tr><td>Incoming polymer</td><td>Check polymer grade, batch identification and contamination; check drying requirements where relevant.</td><td>An incorrect or damp grade can cause moulding defects or poor performance.</td></tr><tr><td>First machined component</td><td>Measure critical sizes and hole locations from the drawing&#x27;s datums, and trial-fit mating parts.</td><td>Approve the setup before repeating an error across a batch.</td></tr><tr><td>Completed prototype</td><td>Check dimensions, assembly, stability, function, finish and safety against measurable specification criteria.</td><td>Record the failure and revise the relevant feature; repeat the test after modification.</td></tr></tbody></table></div>

For example, a chair prototype can be load-tested under a **defined load and duration**, checked for wobble on a flat surface and inspected for joint movement. State the test conditions and acceptance criterion rather than simply saying “test its strength”. A foam appearance model cannot establish the strength of a production timber chair.

### Go/no-go gauge example and limitations

For a hole specified as **10.00 ± 0.10 mm**, a simplified plain plug-gauge example uses a **GO end corresponding to 9.90 mm** and a **NO-GO end corresponding to 10.10 mm**: GO should enter and NO-GO should not. These are illustrative product limits; real gauge manufacture also allows for gauge tolerances and wear. For an external shaft, the limit-gauge arrangement is reversed: the GO opening relates to the largest permitted shaft size.

The gauge is fast for repeated production, but it **does not report the actual dimension or identify every possible defect**. Use numerical measurement to diagnose a drifting process; check and maintain the gauge itself.

### Making inspection effective

Use calibrated instruments with suitable resolution; record readings and isolate non-conforming parts. If dimensions drift, investigate tool wear, workholding, material variation or machine settings before restarting. Sampling reduces inspection time but may miss individual faults; safety-critical features may justify 100% inspection. Inspection finds defects; correcting the cause prevents repeated waste.

### Inspection methods
- **Visual inspection and touch:** look or feel for scratches, cracks, poor assembly, surface damage and finish defects.
- **Colour matching:** compare the product with an approved colour reference to identify variation between batches.
- **Chemical analysis or sample testing:** check material composition or another specified property when it cannot be confirmed by appearance alone.
- **Dimensional checking:** use **digital vernier calipers** for external, internal or depth measurements and **micrometers** for small dimensions requiring greater precision. Compare readings with the **specified tolerance**, not simply the nominal size.
- **Interval sampling:** inspect products at defined points in a run, such as every hundredth item, to monitor whether the process remains within limits.

### Inspection levels
| Level | What happens | Main consideration |
|---|---|---|
| **100% inspection** | Every item or specified feature is checked. | More thorough coverage, but slower and more expensive; inspection itself is not infallible. |
| **Normal inspection (sampling)** | A defined sample is inspected from a batch or at intervals. | Reduces checking time, but an unchecked item could still be defective. |
| **Reduced inspection** | A smaller or less frequent sample is checked when a consistently reliable process justifies it. | Saves resources, but inspection should increase if quality becomes less reliable. |

The level depends on the risk of failure, the number of products, process history and inspection cost.

### Destructive versus non-destructive testing
| Destructive testing | Non-destructive testing (NDT) |
|---|---|
| Tests a specimen to failure or leaves it unusable to establish its limits. | Checks an item without damaging it so it can still be used or sold. |
| Examples: a **tensile test to fracture** or an **impact test** that breaks a sample. | Examples: **visual inspection, X-rays** to reveal internal flaws and **ultrasound** to detect internal discontinuities. |
| Usually performed on **representative samples**, because the tested pieces are sacrificed. | May be used on **samples or every item**, including high-value or safety-critical components. |

Testing under **controlled laboratory conditions**, following a consistent procedure, helps make results reliable and comparable with specification limits.

### Coordinate measuring machines (CMMs)
A **coordinate measuring machine (CMM)** uses a probe to record points on a component and calculate **sizes, distances, positions and geometric features**. Measurements can be compared with a CAD model or drawing to check tolerances. The collected geometry can also support **reverse engineering** into a 3D CAD model.

CMMs are useful for precise and repeated inspection of complex parts, but the achievable accuracy depends on the machine, setup, environment and calibration; **no single tolerance applies to every CMM**.

### Acting on QC results
A failed product may be **rejected, reworked or investigated**. Recording the type and frequency of faults helps identify recurring issues, such as worn tools or incorrect machine settings, so the production process and QA procedures can be improved. **QC finds defects; QA helps prevent their recurrence.**
