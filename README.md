# Modelling in CATIA V5: a butterfly valve, three surface models and a rule-driven actuator

*M1 International Master in Transportation and Energy, INSA Hauts-de-France · Design Process · autumn 2025*

In the Design Process course I learned CATIA V5 by working through a series of tutorial exercises. Together they cover four ways of building a model: solids from sketches (Part Design), free-form surfaces (Generative Shape Design), assemblies of parts held together by constraints (Assembly Design), and models driven by parameters and rules (Knowledgeware, CATIA's tools for knowledge-based engineering). This page collects the eleven files I produced, shows what each one is, and looks inside the two that go furthest: the valve assembly and the rule-driven actuator.

| | |
|---|---|
| **Course** | Design Process (M1, INSA Hauts-de-France) |
| **Work** | Individual tutorial exercises, autumn 2025 |
| **Software** | CATIA V5; the files were saved in releases V5R21 and V5R22 |
| **Workbenches** | Part Design, Generative Shape Design, Assembly Design, Knowledgeware |
| **Files** | 10 parts and 1 assembly, in [`models/`](models/) |

## In short

- **Eleven CATIA files:** a five-part butterfly valve (body, shaft, disc, cover and arm) and its assembly; three surface models (an exhaust pipe, a cosmetics flask and a telephone handset); and a knowledge-based model of a linear actuator.
- **The valve assembly** holds its five parts in place with 12 constraints: one part fixed, six coincidences, four surface contacts and one angle.
- **The actuator** carries its design logic inside the model: a rule picks two sizes from the push load in three bands, a second rule colours the part by type, and a formula keeps one length 10 mm longer than another.

## The models

| | | | |
|:---:|:---:|:---:|:---:|
| ![Valve assembly](images/valve_assembly.jpg) | ![Valve body](images/valve_body.jpg) | ![Axis](images/axis.jpg) | ![Obturator](images/obturator.jpg) |
| Valve assembly | Valve body | Axis (shaft) | Obturator (disc) |
| ![Cover](images/cover.jpg) | ![Arm](images/arm.jpg) | ![Exhaust pipe](images/exhaust_pipe.jpg) | ![Flask of cosmetics](images/flask_of_cosmetics.jpg) |
| Cover | Arm | Exhaust pipe | Flask of cosmetics |
| ![Handyphone](images/handyphone.jpg) | ![KBE linear actuator](images/kbe_linear_actuator.jpg) | ![Valve body, second version](images/valve_body_assembly.jpg) | |
| Handyphone | KBE linear actuator | Valve body, second version | |

*The previews CATIA saves inside each file, shown at twice their stored size of 130 × 110 pixels.*

| Model | What it is | Workbench | Main features stored in the file |
|---|---|---|---|
| Valve body | The housing: a short tube with a boss for the shaft | Part Design | Pad, Shaft, Hole, Edge fillet, Circular pattern |
| Axis | The shaft that turns the disc | Part Design | Shaft, Pocket, Chamfer |
| Obturator | The disc that closes the bore | Part Design | Pad, Pocket |
| Cover | A round cover with a ring of holes | Part Design | Pad, Pocket, Circular pattern |
| Arm | The lever that turns the shaft | Part Design | Pad, Pocket, Mirror |
| Valve assembly | The five parts put together | Assembly Design | Fix, Coincidence, Surface contact, Angle |
| Exhaust pipe | A curved pipe between two flanges | Generative Shape Design and Part Design | Sweep, Multi-sections surface, Split, Thick surface, Pad, Hole, Rectangular pattern, Edge fillet |
| Flask of cosmetics | A bottle with a tapered, curved body | Generative Shape Design | Multi-sections surface, Revolve, Extrude, Edge fillet |
| Handyphone | The shell of a telephone handset | Generative Shape Design and Part Design | Sweep, Extrude, Split, Close surface |
| KBE linear actuator | An actuator sized by rules | Part Design and Knowledgeware | Pad, parameters, a formula, two rules |

The feature lists come from the type names stored in each file, so they show which tools a model uses, not how many times.

## The valve and its assembly

The valve is a butterfly valve: a disc (the obturator) sits across the bore of the body and turns on a shaft, so a quarter turn takes it from closed to open. The arm on top of the shaft is the lever that turns it, and the cover sits on top of the body, around the shaft. Each part is a solid built from sketches. The body, for example, uses a Shaft (a profile revolved about an axis), Pads, Holes, and a circular pattern that repeats holes around a circle.

In the assembly, the parts are positioned by constraints rather than by moving them by hand. The file holds twelve:

| Constraint | How many | What it does |
|---|---|---|
| Fix | 1 | Holds one part in space, so that every other part is placed relative to it |
| Coincidence | 6 | Makes two axes, planes or points coincide, for example the shaft's axis with the axis of its bore |
| Surface contact | 4 | Puts one face against another, for example a shoulder against the body |
| Angle | 1 | Sets an angle between two elements |

Once the shaft is lined up with its bore and seated against its shoulder, the only movement left to the shaft, the disc and the arm is a rotation about the shaft. The angle constraint most likely fixes that rotation, and with it how far the valve is open; the file does not store its value in readable form.

There are two saved versions of the body: `Valve body.CATPart` (saved in V5R21) and `Valve Body assembly.CATPart` (saved later in V5R22). In the assembly tree, the shaft appears as `Tutorial axix` and the arm, by elimination, under the default name `Part3`.

## Three surface models

For shapes that are not prisms or revolutions, CATIA works in two steps: first build the skin as surfaces, then turn the skin into a solid.

- **Exhaust pipe.** The pipe follows a curved path between two flanges. Its skin comes from a sweep (a profile moved along a curve) and a multi-sections surface (a skin stretched through several cross-sections), and Thick Surface turns the skin into a wall. The flanges are Pads with bolt holes (Hole, Rectangular pattern).
- **Flask of cosmetics.** The curved, tapered body is built from multi-sections, revolved and extruded surfaces, with filleted edges.
- **Handyphone.** The handset's skin comes from swept and extruded surfaces trimmed against each other with Split; Close Surface then fills the closed skin to make a solid.

## Knowledge-based engineering: the linear actuator

In knowledge-based engineering (KBE), a model carries its design rules as well as its shape: change an input and the rules resize the part [3]. CATIA's Knowledgeware provides the building blocks: **parameters** (named values with units), **formulas** (one parameter computed from others), **rules** (if-then logic that sets several parameters at once) and **checks** (tests that warn when a condition fails) [1].

The actuator model is a rod with a square block at one end. Its parameters include `Push Load` (a force), `STROKE` (a length) and a text parameter that takes one of four values: TS, BA, TF or FL. Three pieces of logic connect them.

**A formula** makes one length 10 mm longer than another (`#1_ + .01`, in metres). In the file it sits next to the `STROKE` parameter.

**A sizing rule**, with `#1_` the push load and `#2_` and `#3_` two lengths it sets. The text below is copied from the file:

```
if #1_ >0 and #1_  <= 25
{
    #2_ = .050
    #3_ = .830
}
else if #1_  > 25 and #1_  <= 50
{
    #2_ =.063
    #3_ =1.010
}
else if #1_  > 50 and #1_  <= 100
{
    #2_ = .080
    #3_ =1.010
}
```

Numbers without units are read in SI units, newtons and metres:

| Push load | First length | Second length |
|---|---|---|
| 0 to 25 N | 50 mm | 830 mm |
| 25 to 50 N | 63 mm | 1,010 mm |
| 50 to 100 N | 80 mm | 1,010 mm |

Above 100 N, or at zero, no branch applies and both lengths keep their previous values, so the model gives no warning. A check, or a final `else` branch, would catch that.

**A colour rule** paints the part by type: TS red, BA yellow, TF light grey and FL navy.

```
if #1_ == "TS"      { #2_.Color = "#FF0000" }
else if #1_ == "BA" { #2_.Color = "#FFFF00" }
else if #1_ == "TF" { #2_.Color = "#C0C0C0" }
else if #1_ == "FL" { #2_.Color = "#000080" }
```

*(Line breaks condensed from the file.)* The file stores the text of both rules in readable form, but not which parameters `#2_` and `#3_` are linked to. Opening the model in CATIA shows the links in the specification tree.

## Opening the files

- CATIA V5R22 (V5-6R2012) or a later release opens all eleven files. A file saved in a later release cannot be opened in an earlier one.
- Keep the files of the valve in one folder, so that `Valve assembly.CATProduct` finds its parts. If CATIA reports a missing part, **File > Desk** lets you point it to the file.

## The rest of the course

The course also looked at CAD and manufacturing software more widely. With Hani Sarieddine, I prepared a presentation on CAM, PLM and 3D printing in Industry 4.0 (dated 16 December 2025), built around a 2022 survey of CAD trends in manufacturing. It relied on the survey's charts, so it is not reproduced here.

## What I would do next

1. **Drawings:** produce 2D drawings of the valve parts in Generative Drafting, with dimensions and tolerances.
2. **Motion:** turn the assembly into a mechanism in DMU Kinematics, with a revolute joint on the shaft, and check that the disc clears the bore through a full quarter turn.
3. **A safer rule:** add a check for loads outside 0 to 100 N, and move the three size bands into a design table so that new sizes can be added without editing the rule.
4. **Mass properties:** apply materials and compare the parts' masses with Measure Inertia.

## Files

```
├── README.md
├── images/   the preview stored in each CATIA file, enlarged to 260 × 220 pixels
└── models/   the 10 CATParts and the CATProduct, as saved
```

## References

1. Dassault Systèmes, [CATIA](https://www.3ds.com/products/catia), product page.
2. Wikipedia, [Butterfly valve](https://en.wikipedia.org/wiki/Butterfly_valve).
3. G. La Rocca, "Knowledge based engineering: between AI and CAD. Review of a language based technology to support engineering design", *Advanced Engineering Informatics*, 26(2), 159–179, 2012. [doi:10.1016/j.aei.2012.02.002](https://doi.org/10.1016/j.aei.2012.02.002)

---

*Individual coursework by Ashikur Rahaman for the Design Process course at INSA Hauts-de-France. The models follow the course's CATIA tutorials; the descriptions of what is inside each file were added later.*
