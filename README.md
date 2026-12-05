# Modelling in CATIA V5: a butterfly valve assembly and a rule-driven actuator

*M1 International Master in Transportation and Energy, INSA Hauts-de-France · Design Process · autumn 2025*

In the Design Process course, Prof. Dominique Deneux taught CATIA V5 through step-by-step tutorials and a lab on knowledge-based engineering. Together they cover four ways of building a model: solids from sketches (Part Design), free-form surfaces (Generative Shape Design), assemblies of parts held together by constraints (Assembly Design), and models driven by parameters and rules (Knowledgeware, CATIA's tools for knowledge-based engineering). This page collects the eight files I saved during the course, from September to December 2025, shows what each one is, and looks inside the two that go furthest: the valve assembly and the rule-driven actuator.

| | |
|---|---|
| **Course** | Design Process (M1, INSA Hauts-de-France) |
| **Teacher** | Prof. Dominique Deneux |
| **Work** | Individual tutorial exercises and a KBE lab, September to December 2025 |
| **Software** | CATIA V5R22 (SP6) |
| **Workbenches** | Part Design, Generative Shape Design, Assembly Design, Knowledgeware |
| **Files** | 7 parts and 1 assembly, in [`models/`](models/) |

## In short

- **Eight CATIA files:** the five parts of a butterfly valve (body, shaft, disc, cover and arm) and their assembly; a telephone handset built from surfaces, left unfinished; and a knowledge-based model of a linear actuator.
- **The valve assembly** holds its five parts in place with 12 constraints: one part fixed, six coincidences, four surface contacts and one angle.
- **The actuator** carries its design logic inside the model: one rule picks the actuator size (ATL 50, 63 or 80) from the stroke and the push load, or reports that none fits; a second rule colours the front attachment by type; and a formula makes the tube 10 mm longer than the stroke.

## The models

| | | | |
|:---:|:---:|:---:|:---:|
| ![Valve assembly](images/valve_assembly.jpg) | ![Valve body](images/valve_body.jpg) | ![Axis](images/axis.jpg) | ![Obturator](images/obturator.jpg) |
| Valve assembly | Valve body | Axis (shaft) | Obturator (disc) |
| ![Cover](images/cover.jpg) | ![Arm](images/arm.jpg) | ![Handyphone](images/handyphone.jpg) | ![Linear actuator](images/kbe_linear_actuator.jpg) |
| Cover | Arm | Handyphone (unfinished) | Linear actuator (KBE) |

*The previews CATIA saves inside each file, shown at twice their stored size of 130 × 110 pixels. Each shows the model as it was on screen when the file was last saved.*

| Model | File | What it is | Workbench | Main features stored in the file |
|---|---|---|---|---|
| Valve body | `010 Valve Body.CATPart` | The housing: a short tube with a boss for the shaft | Part Design | Pad, Shaft, Hole, Edge fillet, Circular pattern; steel material |
| Arm | `020 Arm.CATPart` | The lever that turns the shaft | Part Design | Pad, Pocket, Mirror |
| Axis | `030 Axis.CATPart` | The shaft that turns the disc | Part Design | Shaft, Pocket, Chamfer |
| Cover | `040 Cover.CATPart` | A round cover with a ring of holes | Part Design | Pad, Pocket, Circular pattern; aluminium material |
| Obturator | `050 Obturator.CATPart` | The elliptic disc that closes the bore | Part Design | Pad, Pocket; aluminium material |
| Valve assembly | `060 Valve Assembly.CATProduct` | The five parts put together | Assembly Design | Fix, Coincidence, Surface contact, Angle |
| Handyphone | `handyphone.CATPart` | The skin of a telephone handset, unfinished | Generative Shape Design | Sweep, Extrude, Intersect, Split |
| Linear actuator | `actuator.CATPart` | An actuator sized by rules | Part Design and Knowledgeware | Pad, parameters, a formula, two rules |

The feature lists come from the type names stored in each file, so they show which tools a model uses, not how many times.

## The valve and its assembly

The valve is a butterfly valve [2]: a disc (the obturator) sits across the bore of the body and turns on a shaft, so a quarter turn takes it from closed to open. The arm on top of the shaft is the lever that turns it, and the cover sits on top of the body, around the shaft. Each part is a solid built from sketches. The body, for example, uses a Shaft (a profile revolved about an axis), Pads, Holes, and a circular pattern that repeats holes around a circle.

In the assembly, the parts are positioned by constraints rather than by moving them by hand. The file holds twelve, and their numbers follow the order of the assembly tutorial exactly, which shows what each one does:

| Part | Constraints in the file | What they do |
|---|---|---|
| Valve body | Fix.1 | Holds the body in space, so that every other part is placed relative to it |
| Axis (shaft) | Coincidence.2, Surface contact.3 | Puts the shaft's axis on the axis of its bore; the contact sets its height |
| Cover | Surface contact.4, Coincidence.5 and .6 | Seats the cover on the top face of the body and lines up two pairs of holes |
| Arm | Coincidence.7, Surface contact.8, Angle.9 | Puts the arm on the shaft's axis and against the cover, at an angle between the keyholes of the shaft and the arm (180° in the tutorial) |
| Obturator (disc) | Surface contact.10, Coincidence.11 and .12 | Seats the disc in the shaft's pocket and lines up two pairs of fixing holes |

That makes one fix, six coincidences, four surface contacts and one angle. Nothing ties the shaft's rotation to the body, so the shaft, the disc and the arm can still turn together about the shaft's axis: the one movement a valve needs.

## A surface model: the handset, unfinished

For shapes that are not prisms or revolutions, CATIA works in two steps: first build the skin as surfaces, then turn the skin into a solid. The handset tutorial sweeps one arc along another, extrudes a second profile, splits the swept surface where the two meet and sweeps a new profile along that intersection curve. It then joins and trims the surfaces, mirrors them twice and closes the skin into a solid.

My file holds the first part of that sequence (sweep, extrude, intersect and split features) and none of the join, trim, symmetry or Close Surface steps, so the handset is still an open skin, as its preview shows.

## Knowledge-based engineering: the linear actuator

In knowledge-based engineering (KBE), a model carries its design rules as well as its shape: change an input and the rules resize the part [3]. CATIA's Knowledgeware provides the building blocks: **parameters** (named values with units), **formulas** (one parameter computed from others), **rules** (if-then logic that sets several parameters at once) and **checks** (tests that warn when a condition fails) [1].

The lab asked for a parametric linear actuator. Two inputs, the push load (in kN, set by the load to be moved) and the stroke (in mm, the travel needed), select one of three catalogue models, ATL 50, ATL 63 or ATL 80, or none. The geometry is simplified: a cube whose side matches the model (50 mm for an ATL 50), a tube 10 mm longer than the stroke, and an optional front attachment, BA, TS, TF or FL, shown as a coloured volume.

My model follows that brief. Its inputs are `stroke` (a length), `PushLoad` (a force) and a text parameter for the front attachment, and three pieces of logic connect them. The comments CATIA adds to each rule date the sizing rule to 14 October 2025 and the colour rule to 15 December 2025. The file stores the text of the formula and the rules and the type of each argument, but not which parameter `#1_`, `#2_` and so on stand for; the types and the lab brief make that clear, and opening the model in CATIA shows the links in the specification tree.

**A formula** sets the tube length: `#1_ +10mm`, where `#1_` is the stroke.

**A sizing rule** picks the model, with `#1_` the stroke, `#2_` the push load and `#3_` to `#5_` the three sides of the block. The text below is copied from the file:

```
If #1_ <=800mm and #2_ <=25000N{
    #3_=50mm
    #4_=50mm
    #5_=50mm
}
else if #1_ <=1000mm and #2_ <=50000N
{
    #3_ =63mm
    #4_ =63mm
    #5_ =63mm
}
else if #1_ <=1100mm and #2_ <=100000N
{
    #3_ =80mm
    #4_ =80mm
    #5_ =80mm
}
else Message("Sorry, no solution")
```

| Stroke | Push load | Model | Block |
|---|---|---|---|
| up to 800 mm | up to 25 kN | ATL 50 | 50 × 50 × 50 mm |
| up to 1,000 mm | up to 50 kN | ATL 63 | 63 × 63 × 63 mm |
| up to 1,100 mm | up to 100 kN | ATL 80 | 80 × 80 × 80 mm |
| over 1,100 mm | or over 100 kN | none | a message: "Sorry, no solution" |

The branches are tried in order, so the rule picks the smallest model that meets both limits: a 900 mm stroke at 10 kN gets an ATL 63, because the stroke is too long for an ATL 50. Every value carries its unit (`800mm`, `25000N`), so the rule does not depend on the units CATIA assumes for bare numbers.

**A colour rule** paints the front attachment by type: TS white, BA blue, TF red and FL green.

```
if #1_ == "TS"      { #2_.Color = "#FFFFFF" }
else if #1_ == "BA" { #2_.Color = "#0000FF" }
else if #1_ == "TF" { #2_.Color = "#FF0000" }
else if #1_ == "FL" { #2_.Color = "#00FF00" }
```

*(Line breaks and spaces condensed from the file.)* In the preview above, the attachment at the end of the tube is green: the model was saved with FL selected.

## Opening the files

- CATIA V5R22 (V5-6R2012) or a later release opens all eight files. A file saved in a later release cannot be opened in an earlier one.
- Keep the six valve files in one folder, so that `060 Valve Assembly.CATProduct` finds its parts. If CATIA reports a missing part, **File > Desk** lets you point it to the file.

## The rest of the course

The course also looked at CAD and manufacturing software more widely. With Hani Sarieddine, I prepared a presentation on CAM, PLM and 3D printing in Industry 4.0 (dated 16 December 2025), built around a 2022 survey of CAD trends in manufacturing. It relied on the survey's charts, so it is not reproduced here.

## What I would do next

1. **Finish the handset:** join, trim and mirror the surfaces, close the skin into a solid and give it a material, as the tutorial ends.
2. **A check and a design table for the actuator:** the two KBE tools from the lab that my model does not use yet. A check would flag an impossible request in the specification tree, not only in a message, and a design table would hold the three sizes, so that a new size becomes a new row rather than a new branch of the rule.
3. **Motion:** turn the assembly into a mechanism in DMU Kinematics, with a revolute joint on the shaft, and check that the disc clears the bore through a full quarter turn.
4. **Drawings:** produce 2D drawings of the valve parts in Generative Drafting, with dimensions and tolerances.

## Files

```
├── README.md
├── images/   the preview stored in each CATIA file, enlarged to 260 × 220 pixels
└── models/   the 7 CATParts and the CATProduct, as saved
```

## References

1. Dassault Systèmes, [CATIA](https://www.3ds.com/products/catia), product page.
2. Wikipedia, [Butterfly valve](https://en.wikipedia.org/wiki/Butterfly_valve).
3. G. La Rocca, "Knowledge based engineering: between AI and CAD. Review of a language based technology to support engineering design", *Advanced Engineering Informatics*, 26(2), 159–179, 2012. [doi:10.1016/j.aei.2012.02.002](https://doi.org/10.1016/j.aei.2012.02.002)

---

*Individual coursework by Ashikur Rahaman for Prof. Dominique Deneux's Design Process course at INSA Hauts-de-France. The models follow the course's CATIA V5 tutorials and KBE lab brief; the descriptions of what is inside each file were added later.*
