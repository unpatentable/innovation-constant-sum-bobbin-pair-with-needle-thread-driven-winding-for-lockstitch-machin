# Constant-Sum Bobbin Pair with Needle-Thread-Driven Winding for Lockstitch Machines

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Sustainable Production](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=sustainable-production)

---

### Why We Invented This Technology
On a lockstitch sewing machine, the lower thread sits on a small bobbin hidden under the needle plate, so it runs out unseen, often mid-seam. The operator must stop, swap it, unpick and restitch, or change early and discard good thread. Those affected are a large share of the roughly 60-75 million people working in textiles, clothing and footwear (background estimate, not checked here), mostly women and often on piece rates or strict quotas, plus many millions of tailors and home sewers. Trade sources put a change at 30-60 seconds, 15-20 times a day per machine on long runs. That works out to about 7.5-20 minutes, or 1.6-4% of an 8-hour shift, before any rework. These are vendor estimates, not a formal time study. The harm is modest per person and not life-threatening: lost pay, missed quotas, rejected seams and wasted thread. Billions of people wear the clothes, but the friction falls on those who sew them. Run-out detectors and automatic changers have been patented for decades, yet the hidden bobbin is still a routine interruption on ordinary machines. If nothing changes, low-paid workers keep absorbing the loss every shift.

### The Innovation
## Abstract
A lockstitch machine hides its lower thread but not its upper thread, and it consumes the two at nearly equal rates. This clamp-on device lets the moving needle thread turn a small drum that winds a visible spare bobbin at the rate the hidden bobbin empties. When the spare reaches a mark, the hidden bobbin is down to a known reserve, so the operator finishes the seam and swaps the two. The reserve is not discarded: new thread is joined to it and wound on top. The pair therefore holds a nearly constant total, like an hourglass. It needs no electronics, power, stitch counting or drilling, and suits treadle machines using standard round bobbins.

## Background & Prior Work
Known remedies look into the hook or calculate its contents. Examples are [Singer's optical indicator](https://www.freepatentsonline.com/4178866.html), a [bobbin with a visible reserve](https://patents.google.com/patent/US2340574A/en) and [bobbin-rotation sensing](https://patents.google.com/patent/US5161475). Automatic changers target industrial machines.

The closest art is [US3832960A](https://patents.google.com/patent/US3832960). It measures needle thread as a proxy for bobbin thread, stops sewing at a preset yardage, and includes a separately metered winder for preparing replacements. That idea is not claimed here. This concept removes the count: needle-thread motion itself winds the spare, whose diameter is both memory and display. It also keeps the leftover as a permanent, reused reserve, and corrects ratio error using the reserve seen at each swap.

## Competitive Landscape & Strategic Edge
Juki, Brother and other manufacturers offer electronic thread monitoring or stitch counting on some machines, mainly for factories. Home users rely on clear bobbins, drop-in windows and guesswork. Shaft-driven winders already fill a spare during sewing, but at a rate unrelated to consumption, so a full spare says nothing about the hidden bobbin. That is the missed opportunity: the winder is already in view, and only its drive is wrong. Metering it with needle thread automatically captures changes in stitch length, fabric thickness and backtacking. A second blind spot is treating leftover thread as scrap. Once the reserve is reused, a generous safety margin costs bobbin capacity rather than thread.

## Core Concept
**Inversion and heritage source.** The usual assumption is that the hidden bobbin must be observed. Here it stays hidden, and a visible partner records its state. The model is the split tally stick, whose matched halves let one party's piece verify the other's. Conservation practice supplies two more rules: minimal, reversible intervention, so the device clamps on without drilling a heritage treadle machine; and retention of original material, so old thread stays in service and new thread is added to it.

**Structure.** A bracket clamps beside the spool pin or thread stand, upstream of the needle-thread tension discs. It carries one freely turning rotor with two connected parts:

- **Winding drum:** 30.0 mm diameter and 7 mm wide, with a thin rubber tyre. It enters between the spare bobbin's flanges and presses on the thread surface. A neck of at most 7 mm radius and at least 4 mm length clears the flange.
- **Stepped pulley:** four flat-bottomed grooves with effective diameters of 34.9, 33.0, 30.9 and 29.1 mm. Needle thread makes two turns around one groove.

The spare bobbin spins on a hinged arm that presses it against the drum with about 1 N. As thread builds up, the arm rises and moves a 10:1 pointer. The spare draws from a second spool through a washer tensioner set to 3–6 cN and a fixed central guide. Between pulley and tension discs, a light spring arm stores 15 mm of thread at 10–15 cN to smooth stitch-by-stitch pulls.

**Metering law.** Surface winding makes wound length independent of spare diameter. For each metre leaving the hidden bobbin, the spare gains:

g = q × (D_drum / D_groove) × (1 − σ)

Here q is needle-thread use divided by bobbin-thread use (design range 1.00–1.15, an estimate to verify), and σ is slip (target below 1%). The grooves give drum ratios of 0.86, 0.91, 0.97 and 1.03, so one groove lies on each side of g = 1 throughout that range.

**Constant-sum behaviour.** Let F be spare content at the change mark, T the total on both bobbins and H the hidden content at that moment. Then H = T − F. If g = 1, T never changes, whatever the seam length or swap moment. If g differs from 1, T changes per cycle by (g − 1) × U, where U is bobbin thread sewn. This drift is visible because the removed bobbin's residue goes straight onto the arm, where the same pointer reads it.

**Worked geometry.** Assume a common industrial bobbin with 3.5 mm core radius, 10 mm maximum thread radius and roughly 45 m capacity in Tex 30 thread (estimated from volume and packing density). Set the change mark at 9.4 mm radius:

- F ≈ 87% of capacity, or 39 m. The remaining 6 m of space accepts winding while the last seam is finished. At 10 mm, a latch lifts the bobbin off the drum.
- The green starting band is 15–20% of F (5.9–7.8 m), corresponding to radii of about 4.9–5.2 mm. The pointer magnifies this to nearly 4 mm.

Other bobbin classes need their own scale card and, where flange spacing differs, a matching drum tyre.

**Operating procedure.**

1. *Prime once.* Turn the drum by its knob to wind bobbin A to the change mark and bobbin B into the green band. Put A in the machine and leave B on the arm. Start with the 33.0 mm groove.
2. *Sew.* The pointer climbs as the hidden bobbin empties.
3. *Finish.* At the change mark, the arm trips a small flag and taps a bell. Finish the current seam; do not start another.
4. *Swap.* Cut the spare's supply thread and exchange the bobbins.
5. *Read and correct.* With the residue bobbin on the arm, check the pointer. Above green, move the needle thread one groove larger, which winds less. Below green, move one groove smaller. Within green, change nothing.
6. *Join.* Tie the residue's outer end to the spare supply with a weaver's knot, trim its tails to 2–3 mm, lower the arm and resume.

**The joint.** The joint lies near the reserve level, so it may eventually enter a seam. Over long use, expect about one joint per fill to be sewn, usually near a change. It must therefore pass freely under the bobbin-case spring. For visible topstitching or safety-critical seams, strip the residue before refilling and save it for basting or buttons; restart with a bobbin freshly primed to green. An optional embodiment replaces the knot with a 20–30 mm twisted overlap bonded with reversible starch paste, as used in conservation. Its strength on polyester is unproven, and failure would cause the very run-out being prevented.

**Failure direction.** Hand-pulling extra needle thread winds extra spare thread, so the signal comes early, which is safe. The unsafe cases are pulley slip, an exhausted spare supply and a jammed spare. Each leaves the pointer stationary during sewing, so a striped rotor face makes stoppage obvious.

## Physics & Logical Feasibility
Winding tension (5 cN), rolling resistance (about 3 cN) and bearing drag (1 cN) add roughly 8 cN to the needle thread; loosening the tension discs compensates. With friction coefficient 0.25, two turns can hold a tension ratio of about 23, while about 4 is needed. At 4,000 stitches/min and 3.7 mm per stitch, average thread speed is 0.25 m/s. An 8 g equivalent rotating mass then coasts about 3 mm on stopping, within the spring arm's range.

Starting at the band's lower edge, allow one cycle of 5% ratio error, another sudden 5% shift and 0.1 mm trip error. About 4% of F, or 1.6 m, remains. At an estimated 1.4 m of bobbin thread per metre, that finishes roughly 1.1 m of seam. A mid-band reserve finishes about 4 m. Longer seams require an earlier swap.

## Implementation Readiness & Key Constraints
All parts are conventional: moulded or turned rotor, miniature bearings, wire springs and a clamp. A staged programme could fit within 18 months and $230,000 (planning estimate): prototypes $40,000, bench tests $45,000, multi-site trials $90,000, tooling $45,000 and open documentation $10,000.

Bench gates should come first:

- Slip below 1% from treadle speed to 4,000 stitches/min.
- Reserve prediction within ±5% of F over 50 consecutive swaps.
- 100 consecutive knots passing the bobbin-case spring at 20–30 cN.
- No measurable loss of stitch balance after tension adjustment.

The main uncertainties are winding firmness at low tension and actual q across fabrics. Long-shuttle vintage machines use narrow, elongated bobbins and need a separate traversing version; the base design excludes them.

## Utility & Purpose
The device tells an operator before starting a seam whether the hidden thread will last, within the stated seam limits. It prevents unpicking, overlapped restarts and early disposal of usable thread. It does not abolish bobbin changes; it moves them to seam boundaries and removes separate winding. Holding a reserve reduces usable thread per fill, so 18 daily changes could become about 22. Against a 45-second change, time is saved only if the new swap takes under about 37 seconds, before counting avoided rework. Beneficiaries include piece-rate workers, home tailors, repair shops, training centres and treadle users without reliable electricity.

## Potential Applications & Impact
Immediate uses are garment assembly, alterations, upholstery and domestic sewing with standard round bobbins. Twin-needle machines would need one unit per needle and hook. Embroidery is a poor first target because its upper and lower consumption can differ greatly and vary by design.

The broader principle is a constant-sum pair: where a hidden consumable is used in proportion to a visible one, let the visible flow refill a matching reserve. Researchers could test it on other paired-feed processes, such as two-part dispensing or wire feeding. Within sewing, it could encourage makers to supply consumption-metered winders as standard and to regard partial bobbins as working stock. Its long-term value is showing that some monitoring tasks can be done by the material flow itself, repairably and without data infrastructure.

## Market/Adoption Feasibility (If Applicable)
Estimated parts cost is $4–8 at volumes of several thousand, suggesting a retail price of $12–20; local lathe-made or printed versions may suit repair shops. Existing bobbins, thread and cases remain in use. A second spool is required, though many industrial stands already hold one for winding. Frequent colour changes are the main barrier: each regular colour needs its own stored bobbin pair, so single-colour production should adopt first. Sewing-machine mechanics and thread sellers are natural distribution channels. The unit has no electrical parts, but sellers must still meet local product-safety and machine-guarding rules, and factories should approve joints with buyers.

## Risk & Counterarguments
The strongest objection is that a knot in a seam may be unacceptable; the strip-and-save mode answers this but loses full thread reuse in the seam. Another is that operators may ignore the groove correction, allowing drift to consume the reserve. Extra thread drag could disturb delicate fabrics or weak thread. Lint can cause slip, and uneven winding can shift the trip point, so weekly cleaning is needed. A broken or skipped joint defeats the reserve entirely. Skilled operators may also prefer larger bobbins or their own judgement. Time savings must be demonstrated without using them to raise piece-rate quotas, and the rotor needs a finger and hair guard.

## Open Questions & Future Research Directions
Key questions are how q varies with fabric, stitch length and thread tension, and whether four grooves are the fewest that work. Studies should compare knots, twisted overlaps and stripped residues for passage, seam strength, appearance and washing durability. Once variation is measured, the green band may be narrowed to about 8–12% of F, recovering capacity and reducing changes. A passive linkage could let the residue reading select the groove automatically, provided it stays affordable. Further work could address long-shuttle bobbins, a simple level-wind guide and swap ergonomics. Trials should report surprise run-outs, discarded metres and total change time separately.

## Novelty Threshold Justification
**Medium Novelty.** Needle-thread metering, spare winding during sewing, surface winding and thread joining are individually known, and [US3832960A](https://patents.google.com/patent/US3832960) comes close by combining the first two through measured yardage. The departure is one interaction: needle-thread travel directly winds a spare whose diameter replaces the counter; the unused residue becomes that spare's core; and the residue reading corrects the next cycle's drive ratio. Together these form a constant-sum pair with visible, bounded error. The three searches did not surface this combination. They returned excerpts rather than full specifications, so this is a preliminary assessment, not a legal opinion on patentability or freedom to operate.

## References & Prior Art Checks
- [US3832960A](https://patents.google.com/patent/US3832960), needle-thread monitor (closest)
- [US4192243A](https://patents.google.com/patent/US4192243A/en), thread-driven measuring wheel
- [US4178866](https://www.freepatentsonline.com/4178866.html), optical run-out indicator
- [US2340574A](https://patents.google.com/patent/US2340574A/en), visible-reserve bobbin
- [US5161475A](https://patents.google.com/patent/US5161475), bobbin-rotation sensing
- [US5769016](https://www.freepatentsonline.com/5769016.html), Juki bobbin-exchange judging
- [US4216733](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4216733), automatic in-machine winding
- From recall: split tally sticks; conservation principles of minimal intervention and reversibility

**Prior art searched:**
1. "patent lockstitch sewing machine bobbin thread run-out indicator measuring needle thread consumption mechanical counter wheel upper thread drives": used US3832960A, US4192243A, US4178866, US2340574A, US5161475A.
2. "patent sewing machine spare bobbin wound during sewing at rate proportional to lower thread consumption, full spare bobbin signals bobbin in shuttle is empty": used US3832960A.
3. "patent bobbin winder driven by needle thread pull while sewing, winds second bobbin same length as thread consumed, bobbin full indicates shuttle bobbin exhausted, partly used bobbin refilled residual thread knotted": used US3832960A, US5769016, US4216733.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/constant-sum-bobbin-pair-with-needle-thread-driven-winding-for-lockstitch-machines)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-constant-sum-bobbin-pair-with-needle-thread-driven-winding-for-lockstitch-machines)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-constant-sum-bobbin-pair-with-needle-thread-driven-winding-for-lockstitch-machines)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Constant-Sum-Bobbin-Pair-with-Needle-Thread-Driven-Winding-for-Lockstitch-Machines.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Constant-Sum-Bobbin-Pair-with-Needle-Thread-Driven-Winding-for-Locksti.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Constant-Sum-Bobbin-Pair-with-Needle-Thread-Driven-Winding-for-Locks.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1Ldc9fDp9E_6pzx-kk0-xGST1NhEOw8coqMTRHeXVcQ)
- [View Implementation Guide on Arweave](https://arweave.net/5g7w3VvsPZ-e54QGCD1q2xYTVI0UapyvIV9OMm5uIB4)

**Suggested Citation:**
> Unpatentable.org (2026). *Constant-Sum Bobbin Pair with Needle-Thread-Driven Winding for Lockstitch Machines.* Defensive Publication Series.
> https://unpatentable.org/innovation/constant-sum-bobbin-pair-with-needle-thread-driven-winding-for-lockstitch-machines

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Sustainable Production",
  "published": "2026-12-26",
  "arweave_main_tx": "1Ldc9fDp9E_6pzx-kk0-xGST1NhEOw8coqMTRHeXVcQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "5g7w3VvsPZ-e54QGCD1q2xYTVI0UapyvIV9OMm5uIB4",
  "value_unlocked": "$0.01B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
