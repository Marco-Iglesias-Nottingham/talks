# Speaker guide — Maths Enrichment Lectures

**Mixed undergraduate maths audience · 50 minutes: 45 minutes including activities + 5 minutes discussion.**

## 00:00–01:00 · Title slide

Welcome the audience. Read the title conversationally and say: this is about learning from clues, not needing to see inside something. For a mixed undergraduate maths audience: connect familiar derivatives and integrals to physical models. Introduce every physics symbol; no prior PDE course is needed. Plan: 45 minutes including short activities, then five minutes for questions. Press S for speaker view; use the companion speaker guide if pop-ups are blocked.

## 01:00–02:00 · Three places we cannot easily see

Invite one suggestion for each setting. Accept sound, electricity, vibration, pressure, MRI. Emphasise that we are after properties, not just an ordinary photograph. These three stories will return at the end; no specialist physics is assumed.

## 02:00–03:00 · What made this shadow?

Show only the shadow first. Ask what object might have made it, and take two or three guesses. Press the right arrow once to reveal the cat and toilet brush. The joke is that a very plausible explanation need not be the correct one. We observe an effect and infer its cause: an inverse problem. A different viewing direction could distinguish explanations. Treat the cartoon as a playful illustration, not an exact optical construction. Source: InverseProblems.pptx, offer-holder slide 3, cartoon signed TANKO. The 480 × 392 original is retained; an AI-enhanced copy is used for projection.

## 03:00–05:00 · Different shapes can have the same area

Start with the geometric version of the equal-integral question from offer-holder slides 8–9; the next slide connects it to calculus. Start with the flat rectangle: width one, height one half. Move the slider to the rising triangle: base one, height one, so its area is also one half. Then try a falling triangle and the shapes between. Ask: if a measurement gives only the total shaded area, can we recover the shape? In this family, the endpoint heights add to one, so every trapezium has area one half. Do not yet reveal the extra measurement. If the demo fails, sketch the rectangle and the rising triangle on a unit square. The original four-square puzzle remains available on the companion webpage as an alternative activity, not an additional timed activity.

## 05:00–07:00 · A better measurement can change everything

Connect the geometric activity to integration. Here x is horizontal position and a is slope: a=0 is the flat rectangle, a=1 the rising triangle and a=-1 the falling triangle. The slider's right-hand height r is (1+a)/2. The sloping part integrates to zero over the whole interval, so the total measurement loses all information about a. Over the left half it contributes -a/8. Ask students to solve 1/4-a/8=1/8: a=1. Return briefly to the previous slide, choose “Measure the left half”, and show the match. There are infinitely many lines with the same total area, but the extra measurement selects one in this family. Arbitrary curves can still match both integrals. Repeating an existing measurement may reduce noise; choosing a new one can remove an ambiguity. For an audience less comfortable with integrals, point to the corresponding rectangle and triangle areas.

## 07:00–09:00 · Forwards is a prediction. Backwards is a mystery.

Read the equation as “data equals prediction plus noise”. m can be a whole spatial field, such as conductivity at every point, rather than one number. G includes solving the physical equations with their boundary conditions and then sampling what the sensors measure. In the toy puzzle, G is simply integration. Eta represents measurement noise here; real applications also face model error. Several m values can produce nearly identical data, so inversion is not just reversing a computer programme. Introduce PDE as a partial differential equation: an equation connecting changes in space, and sometimes time. We will read three physical examples without solving them by hand.

## 09:00–11:00 · Finding a plausible explanation

Explain argmin as “choose a candidate m that makes the expression as small as possible”; the set-membership symbol allows more than one minimiser. The squared norm sums squared data discrepancies in this simplified presentation. With unequal noise levels we scale or weight the residuals appropriately. R represents a modelling preference; a typical smoothness penalty is the integral of the squared gradient of m. Lambda is non-negative and controls its influence. Very small lambda may fit noise; very large lambda can smooth away genuine features. This is regularisation: we add information to make an unstable inference useful. In practice we repeatedly propose, predict, compare and update. This objective is an illustration of inverse reasoning, not a claim that every method used in the studies solves this exact optimisation problem. The ensemble methods used in the research also help explore variation between plausible explanations; do not describe EKI as exact posterior sampling.

## 11:00–12:00 · 01 / Looking beneath our feet

Point first to the electrodes, then to the coloured underground image. The electrodes are real instruments, while the coloured picture is reconstructed. Imagine wanting to inspect a slope or embankment without excavating it. Explain that electrical behaviour depends on several properties, including water and material composition.

## 12:00–14:00 · Send in a current. Listen for a voltage.

Start with Ohm’s law: a potential difference drives current; conductivity controls how easily it flows. The gradient points towards increasing potential, so the minus sign gives flow down that gradient. Conservation says that, at steady state and away from sources, current flowing into a tiny region balances current flowing out. Substituting the first equation into the second gives the PDE. x denotes spatial position, in two or three dimensions. This is a spatially varying conductivity field, not just a single circuit resistor. The full electrode model also needs boundary currents, contact effects and a reference potential; we do not derive those here. Resistivity is the reciprocal of scalar conductivity. Different electrode pairs probe different aspects of the field, just as the left-half integral adds information in the puzzle. Current follows distributed paths, not one straight ray.

## 14:00–15:00 · A colourful map is an interpretation

Do not read axes or technical labels. Point to the broad layers and the uncertain boundary. The bottom panel is a model-dependent probability/ensemble summary, not a directly measured rock boundary. The uncertainty depends on physical assumptions and the inference method; agreement with data is not a guarantee. Source deck spells the site “Chenqui”; the paper/site is commonly Chenqi. Retain figure as supplied.

## 15:00–16:00 · One clue can have several explanations

This is why geophysical interpretation uses geological knowledge and other measurements. Explain noise with a bathroom scale giving slightly different readings. Both instrument error and an imperfect model matter. This sets up the later INSIGHT section without prematurely claiming a landslide prediction capability.

## 16:00–17:00 · 02 / Feeling tissue without touching it directly

Ask how a doctor might learn something by gently pressing tissue. We would like an analogous measurement inside the body. Describe the external vibration source and MRI motion measurements. This is a method for estimating mechanical properties; do not imply that stiffness alone diagnoses a disease or that all organs behave alike.

## 17:00–19:00 · A wave equation reveals a material property

Use the jelly and firmer rubber-block analogy before reading the equation. The left side is density times acceleration. The right side measures the restoring force associated with spatial variation of displacement. For a single polarisation in a homogeneous, isotropic, purely elastic medium, the scalar wave equation has speed sqrt(mu/rho). A fourfold modulus increase at fixed density gives twice the speed, not four times. If useful, show this by comparing with the familiar wave equation u_tt=c²∇²u; no derivation is required. In real tissue, the displacement is a vector, geometry and heterogeneity matter, and viscoelasticity produces attenuation and frequency dependence. Do not use the simple speed formula as a general inversion formula for a complex tissue. MRE records motion and uses a suitable model to estimate mechanical properties; stiffness alone is not a diagnosis.

## 19:00–20:00 · From anatomy, to motion, to a property map

Spend time explaining the distinction between these three images, not the colour scales. Panel C is inferred from motion, using assumptions. The image is a literature illustration, not our INSIGHT result and not a kidney study. Mention our Nottingham collaboration with Susan Francis, Deirdre McGrath and Michael Tretyakov. Connect the inferred property map back to the coefficient in the wave equation.

## 20:00–21:00 · 03 / Watching a material being made

Explain a composite with the analogy of reinforcement plus a binding material. Mention lightweight components for transport without quantifying benefits. Walk through the process diagram at a high level. The hard part is getting resin through all the reinforcement before it cures; the closed mould restricts what we can see.

## 21:00–23:00 · Another conservation law: resin flow

Permeability describes how easily fluid flows through the reinforcement; in general it is a tensor because fibres favour some directions. Mu_f is fluid viscosity, distinct from the tissue shear modulus mu on the earlier slide. The negative gradient drives flow towards lower pressure. With an incompressible fluid and a rigid porous skeleton, conservation gives zero divergence within the filled region. Boundary conditions and a moving-front condition complete the model. For a sharp front, its normal speed is the normal Darcy flux divided by porosity. Do not derive that condition on the slide. Highlight the shared divergence-of-coefficient-times-gradient structure with ERT: the same numerical and inverse ideas can be reused. An edge gap or dense patch changes permeability and flow; pressure sensors provide indirect clues. Other inputs, including porosity, viscosity and injection conditions, must be known or included in the inference. The example focuses on recovering K with the other relevant inputs specified.

## 23:00–24:00 · From pressure readings to hidden material properties

This is a research figure, not something the audience must decode fully. Focus on the four columns after the prior: no intentional defect, a central defect, edge race tracking, and combined features. Use the coloured top rows to show localisation; avoid equating every colour fluctuation with a real defect. Say that useful decision support requires validation, not just an attractive reconstruction.

## 24:00–25:00 · The catch: our detective is expensive

Recap the propose–predict–compare loop. Physics simulations can be expensive because they track behaviour over a detailed spatial model. The time adds up across many candidate explanations. This is the opening for AI; it does not remove the need for measurements or inverse reasoning.

## 25:00–27:00 · Teach a fast stand-in using simulated examples

Use the analogy of practice before a performance. The slow simulations are the teacher; the trained model is a fast approximate stand-in, often called an emulator. Training and generating examples cost time and energy upfront. The payoff comes when the same kind of prediction is needed repeatedly. Distinguish held-out testing from memorising examples.

## 27:00–30:00 · DeepONet: two questions, one prediction

Connect this to familiar linear combinations: a signal can be assembled from weighted patterns. The branch receives a finite representation of the material field m and any other varying model inputs. It produces r coefficients. The trunk receives the location x and time t and produces r pattern values. Their dot product gives the predicted pressure; the AI subscript labels the approximate prediction. Both sets of functions are learned during training, so this is not simply a fixed Fourier basis and need not be linear in the material input. This is the basic DeepONet form; implementations may include biases and other variants. Many coordinate queries generate an entire field. In the RTM project, learned outputs include pressure and filling, and the surrogate replaces expensive forward evaluations inside inversion. It does not directly convert measurements into a certain material map, nor does the formula itself guarantee the PDE is satisfied.

## 30:00–33:00 · AI still has to pass an exam

Ask why testing on the examples used for training would be unfair. A familiar exam analogy works well. Explain that excellent average performance can conceal a missed narrow flow path. Testing against a simulator establishes agreement with that simulator; physical experiments are a separate test. This distinction becomes central in INSIGHT.

## 33:00–34:00 · In one research benchmark: hours to seconds

Say “in this particular benchmark” before the numbers. This is a workflow comparison, not a hardware-normalised universal speed-up. The AI method used fewer iterations too. Training had an upfront cost. The point is that rapid repeated prediction can change which applications are practical, not that AI makes all maths instant.

## 34:00–36:00 · Fast is useful only when the answer is trustworthy

Ask what might happen if a network trained on one family of materials sees a very different one. Bring back multiple explanations and noise. Explain that a simulator can be wrong as a model of reality even if its equations are solved accurately, and an emulator adds another approximation. This is constructive scientific checking, not an anti-AI message.

## 36:00–37:00 · Current projects / INSIGHT

Frame this as our current research, not a finished monitoring product. Credit the partnership with the British Geological Survey, UKCEH and Lancaster, and NERC support. INSIGHT aims to connect AI acceleration with reliable subsurface inference. Keep the account at the level of scientific questions.

## 37:00–39:00 · A moving hillside changes the puzzle

Return to the ambiguity slide: an observed change need not be solely a change in water content. If the measuring positions move, the experiment itself has changed. Explain a mesh as small pieces of a virtual hillside, if useful, without showing element-quality metrics. Our numerical work asks how to represent that moving physical setting accurately.

## 39:00–41:00 · A milestone: learning a fixed Hollin Hill model

Use the upper panels as examples of synthetic underground worlds and the lower comparison as an exam against the physics simulator. Do not ask the audience to read the small axes; the webpage offers the figure at full size. State that 0.33% measures prediction agreement, not geological reconstruction accuracy. No single figure represents all errors. The original numerical map and prior are fixed; extending beyond them needs fresh checks.

## 41:00–43:00 · What we are working on next

Geometry-varying emulation is already being studied, and field inversion work is ongoing; “next” means the next reliable capability, not that none of this work has started. Avoid advertising calibrated uncertainty or operational landslide forecasts. Existing fixed-geometry success is a stepping stone. Link the challenges to geometry, probability, numerical computation and learning.

## 43:00–44:00 · Three ideas to take away

Briefly revisit the ground, organ and mould. Ask which of the three ideas the audience found most surprising. Emphasise that the same mathematical way of thinking connects apparently unrelated subjects. Students need not memorise each equation. The shared idea is to infer a coefficient in a physical model from incomplete observations.

## 44:00–45:00 · Where could your maths take you?

Invite students to suggest another inverse problem: astronomy, acoustics, medical imaging, pollution, oceanography. Help them identify the hidden quantity and observable measurements. End the planned spoken section at 45 minutes, including the opening title minute. Move into the five-minute discussion.

## 45:00–50:00 · Questions & discussion

Reserve five minutes. Suggested prompts if needed: Can AI discover something the simulator cannot? What happens if two explanations fit equally well? How would you choose the next measurement? Distinguish mathematical inference from a claim of certainty. For technical questions, offer the research talk and the notes on the companion page.
