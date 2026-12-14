> Published: 2026-05-17 | Last Updated: 2026-12-14

# An Analysis of Display 5 (“Info”) Persistence in Nikon Z-Series Cameras: The Case of the Nikon Z f

On my personal mirrorless camera, the Nikon Z f, I encountered the following behaviors when the Info display was shown on the LCD monitor:

- **A shutter-release button half-press does not restore the through-the-lens image.**
- **The state persists even after power cycling or removing the battery.**

Whether these behaviors occur depends on the camera settings and the preceding sequence of operations. In some cases, they can occur unexpectedly, and promptly restoring the through-the-lens view can be difficult.

These behaviors can depart from a photographer’s natural expectations and may lead to missed photo opportunities.

Initially, I suspected this was simply a bug unique to my camera. However, following formal inquiries with Nikon Support in Japan, Nikon confirmed that these behaviors are **in accordance with its specifications**. Nikon also officially confirmed that several of these and other Info display behaviors occur in the same way on the Nikon Z9 and Z8, in addition to the Z f. Therefore, to uncover the specific triggering conditions and identify potential workarounds, I conducted detailed behavioral observations.

I hypothesize that the phenomena observed here represent the challenges of carrying over the “Information Display (Info)”—a feature inherited from the D-series DSLRs—into mirrorless cameras. Specifically, it may be a visible manifestation of the conflict between legacy and modern system logic, as well as the discrepancy between software consistency and human-expected behavior.

Although I am a complete layman in the field of systems engineering, I share this report in the hope that it will spark meaningful discussions among experts and specialists in the community.

As this analysis was conducted independently by a non-specialist, some terminology or interpretations may be incomplete.

*In this repository, the term “persistence” is used operationally to describe a state in which the camera remains on, or repeatedly returns to, the Info display despite ordinary shooting-recovery operations. It reflects behavior that appears unnatural from the standpoint of consistency with long-standing Nikon shooting-operation expectations—particularly the expectation that a half-press should promptly restore a shooting-ready view. The term does not by itself imply a conclusion regarding Nikon’s internal firmware intent.*

---

## Quick Reading Guide

Readers who want the shortest path to the core issue may begin with:

- [Mechanism via State Transition Diagram](./Mechanism_via_State_Transition_Diagram/README.md)
- [Insights & Hypotheses](./insights.md)
- [Nikon Support Confirmations](./Nikon_Support_Confirmation_Notes/README.md)
- [Post-Publication Updates](./post-publication-updates.md)

*For Japanese readers: 「考察および仮説」の日本語版はこちら:* [考察および仮説 (日本語版)](./insights_ja.md)

These documents provide the main route through the issue: transition diagrams focusing on the problematic areas along with the observed phenomena, the interpretive models for understanding the behavior on-site during shooting, extensive discussions on topics such as the role of the equipment, and subsequent updates to the analysis.


---

## 1. Project Overview

### 1.1 Objective

- Visualization of state transitions involving the "Information Display (Info)" on the Nikon Z f.
- Logical analysis of display priority, state persistence, and the coexistence of legacy and modern architectures within the system under specific operational conditions.
- A comprehensive study based on operational confirmations from Nikon Support regarding the camera's display behavior and transition logic.
- Supplementary observations utilizing a Nikon Z9 procured for testing.

### 1.2 Observed Phenomena

- **Display Priority Persistence:** The "Information Display (Info)" appears to preempt or retain display priority over other operational displays under certain conditions.
- **Recovery Path Removal Through Configuration:** Certain customizations can make standard UI-level recovery paths inaccessible without any explicit system warning.
- **State Persistence:** The status of the "Information Display (Info)" is maintained (resumed) even after cycling the power.
- **Inconsistency of Internal States:** Even when the visual appearance remains identical, the system's response (output) to inputs varies depending on past display history.
- **Persistent Info Display Under Specific Modes:** Under specific conditions such as continuous shooting mode, the "Information Display (Info)" persistently occupies the entire LCD when the user's eye is removed from the viewfinder.

### 1.3 Target Environment

- **Primary Device:** Nikon Z f (Firmware: [ C: Ver. 3.01 ])
- **Supplementary Device:** Nikon Z9 (Firmware: [ C: Ver. 4.00 ]) Procured for testing, Nikon D6

### 1.4 Notes on the Observation Process
<ul>
  
The cases in this repository were developed chronologically through observation, rather than from a predefined state model.

Over time, these observations revealed inconsistencies, hidden dependencies, and visually identical states exhibiting different operational behaviors. Consequently, state definitions, transition interpretations, and classification schemes evolved throughout the investigation process. This evolution—particularly in terms of finer-grained state definitions and specialized Info-state classifications—was most pronounced in contexts related to the Info display.

For this reason, earlier tables intentionally preserve the original coarse-grained observations (Definition A), including ambiguities and apparent inconsistencies that later motivated fine-grained definitions (Definition B) and subsequent refinements to the Info-state classification itself.

Ultimately, this repository is not merely a collection of transition tables, but also a chronological observational record documenting how the underlying display-state structure gradually became visible.
</ul>

### 1.5 Historical Context
<ul>
This repository focuses on observing and analyzing the switching behavior between the Info display and Live View. Accordingly, it is helpful to first examine how Nikon digital cameras have handled and evolved these two interfaces over time. Below is an overview of their progression, with a primary focus on flagship models.
</ul>

- **Info Display**

<ul>

On flagship DSLRs, the Info display originally served primarily as an information-checking surface. Over time, it also became a way to change settings, and by the D5 generation, that access was consolidated into the `[i]` button.

<details>
<summary><strong>DSLR Flagship Notes — Info Display</strong></summary>

##### D3

- The Info display is invoked with the `info` button.
- Its role is primarily to display shooting information.
- Direct settings adjustment from the Info display is not provided.
- The Info display can be dismissed by half-pressing the shutter-release button or by pressing the `info` button.

##### D3S

- The Info display is invoked with the `info` button.
- Pressing `info` while the Info display is shown provides access to 10 selectable items arranged in a 5 × 2 area at the bottom of the screen.
- Selecting an item jumps directly to the corresponding settings screen in the MENU system.
- The Info display can be dismissed by half-pressing the shutter-release button or by operating the `info` button again.

##### D4 / D4S

- The basic interaction follows the D3S model.
- The Info display is invoked with the `info` button.
- Pressing `info` while the Info display is shown provides access to 10 selectable items arranged in a 5 × 2 area at the bottom of the screen.
- Selecting an item jumps directly to the corresponding settings screen in the MENU system.
- The Info display can be dismissed by half-pressing the shutter-release button or by operating the `info` button again.

##### D5

- During viewfinder photography, the Info display is invoked with the `info` button.
- During viewfinder photography, pressing the `[i]` button displays a separate full-screen menu containing eight items.
- Settings can be changed by selecting an item from this menu.
- Although the D5 introduced a touchscreen, the items shown on the Info display itself are not directly operated by touch.
- The Info display can be dismissed by half-pressing the shutter-release button or by pressing `info` again.

##### D6

- During viewfinder photography, the Info display is invoked with the `info` button.
- Actual-unit testing confirms that it can be dismissed either by half-pressing the shutter-release button or by pressing `info` again.
- When the `[i]` button is pressed while the Info display is already shown, a customizable `[i]` menu consisting of 12 items arranged in a 6 × 2 grid is presented in the lower portion of the Info display.
- During still photography, the `[i]` button can also be pressed while the Info display is not already visible. In viewfinder photography, this produces the same Info-background + [i]-menu presentation.
- The 12 items can be customized specifically for the viewfinder-photography / Info-display context.
- Direct touchscreen operation is supported.
- The manual does not clearly describe how the Info display is dismissed.

</details>
</ul>

- **Live View for Still Photography**

<ul>
  
Live View followed a different path. It began primarily as a means of checking composition and focus alongside supplementary information such as grids and histograms. It also eventually gained direct access to some settings, with the `[i]` button taking on that role by the D5 generation.


<details>
<summary><strong>Flagship & Related DSLR Notes — Live View</strong></summary>

##### D3

- Live View is entered by setting the release-mode dial to `Lv` and fully pressing the shutter-release button.
- Two modes are provided:
  - a handheld mode using phase-detection AF;
  - a tripod mode using contrast-detection AF.
- In tripod mode, exposure changes can be checked by switching to exposure preview.
- Changes in the live image and white balance are reflected in real time.
- During Live View, repeated presses of the `info` button cycle through several display configurations. In a typical tripod-mode exposure-preview condition, when the image is not magnified, these include:
  - information display;
  - information display off;
  - framing grid;
  - information display with histogram;
  - electronic level.
- The electronic level was added with firmware version 2.00 and initially provided roll indication only.
- Direct adjustment of ordinary shooting settings from the Live View screen is not supported.
- Monitor brightness can be adjusted directly from Live View; this does not affect the recorded image.

##### D3S

- A dedicated `Lv` button is introduced for entering Live View on the flagship line.
- The other basic Live View characteristics remain broadly similar to those of the D3.

##### D300S — Supplemental Example, Verified on an Actual Unit

The D300S is included here as a useful contemporary comparison even though it is not a flagship model.

- Live View is entered with the `Lv` button.
- It provides:
  - a handheld mode using phase-detection AF;
  - a tripod mode using contrast-detection AF.
- It does not provide the same exposure-preview function described for the D3.
- Instead, the monitor image is automatically adjusted to a brightness intended to make the subject easier to see.
- The physical aperture remains fixed at the value established when Live View begins.
- Repeated presses of the `info` button cycle through:
  - information display;
  - information display off;
  - framing grid;
  - electronic level.
- Direct adjustment of ordinary shooting settings from the Live View screen is not supported.
- Monitor brightness can be adjusted directly without affecting the recorded image.

##### D4 / D4S

- Live View is entered with the `Lv` button.
- The earlier handheld/tripod Live View distinction is removed.
- The mirror remains raised and contrast-detection AF is used.
- Two shooting approaches are provided:
  - one in which the shutter operates during image capture;
  - another in which the shutter remains open and image capture is performed electronically.
- For the first method, exposure changes must be checked using exposure preview.
- In the electronic method, exposure changes are reflected directly without separately entering exposure preview.
- Aperture changes are reflected in the Live View image, allowing depth-of-field changes to be observed.
- The preview button can be used to return to maximum aperture.
- During Live View, repeated presses of the `info` button can cycle through display configurations such as:
  - information display;
  - information display off;
  - framing grid;
  - histogram;
  - electronic level.
- Spot white balance becomes available during Live View, allowing a white-reference area to be selected directly from part of the screen.
- Direct adjustment of ordinary shooting settings from the Live View screen is otherwise not yet provided.
- Live View also provides direct adjustment of:
  - monitor white balance;
  - monitor brightness.
- Monitor brightness does not affect the recorded image.
- The relationship between monitor white balance and the recorded image depends on the selected Live View shooting mode.

##### D5

- Live View is entered with the `Lv` button.
- Contrast-detection AF is used.
- A silent-shooting option can be enabled or disabled, continuing the distinction between the two Live View shooting approaches introduced with the D4 generation.
- Exposure-preview behavior remains broadly similar to the D4 generation.
- Repeated presses of the `info` button cycle through display configurations such as:
  - information display;
  - information display off;
  - framing grid;
  - histogram;
  - electronic level.
- A touchscreen is introduced, allowing the focus position to be selected directly on the Live View image.
- Pressing the `[i]` button during Live View displays a fixed vertical settings list as an overlay.
- Seven items can be accessed from this list.
- These include settings such as:
  - silent-shooting selection;
  - monitor white balance;
  - monitor brightness.
- This is an important transition: Live View is no longer only a shooting/viewing surface, but also becomes a direct entry point for changing settings.

##### D6 — Verified on an Actual Unit

- Live View is entered with the `Lv` button.
- Contrast-detection AF is used.
- Silent photography can be enabled or disabled, continuing the two-mode Live View shooting concept inherited from earlier generations.
- Exposure-preview behavior remains broadly similar to that of the D4 generation.
- Repeated presses of the `info` button cycle through:
  - information display;
  - simplified display;
  - histogram;
  - electronic level.
- During still-photography Live View, pressing the `[i]` button displays the `[i]` menu as an overlay over the through-image.
- The `[i]` menu contains 12 items arranged in a 6 × 2 grid.
- The 12 items can be customized specifically for the Live View context.
- Direct touchscreen operation is supported.
- Touch operation is expanded beyond simply selecting the focus point: the camera can be configured to focus at the touched position and release the shutter when the finger is lifted.


**Note:**

- The D780 implements a hybrid AF system combining phase-detection AF and contrast-detection AF during Live View.
- This is the same AF architecture used in the mirrorless Z 7 and Z 6.

</details>
</ul>

- **Convergence of Info and Live View**

<ul>

The D5 represents an important intermediate stage. On the D5, the same `[i]` button is used from both viewfinder-related and Live View contexts; however, the resulting interfaces are still different.

On the mirrorless side, with the early Z-series cameras, including the Z7 and Z6, Nikon introduced the customizable 12-item `[i]` menu. 
This interface was later brought back to DSLRs, including the D6 and D780.

On the D6 and D780, both major display environments can therefore invoke essentially the same type of settings interface:

> **Info display + `[i]` menu**  
> **Live View + `[i]` menu**

Info and Live View remain different base displays, but both can now support the same configurable interaction layer. This progression reflects how two previously distinct display environments were gradually brought under a common settings-access mechanism.

In mirrorless cameras, this convergence goes further. For example, the functions historically associated with the `info` button for switching supplementary Live View information are taken over by the `DISP` button, while the dedicated `info` button disappears.

This creates the historical background for the present investigation: functions that once belonged to relatively separate display environments increasingly coexist  within a common display architecture.

</ul>

---

## 2. Structure of Observation Records

The detailed observation tables serve as the reference layer for this repository.

They provide the raw observation records, the state definitions, and the step-by-step transition data used to support the analysis. 
They are included for traceability and reproducibility rather than as the main narrative.
Note that these transition tables and state definitions also serve as a chronological record, reflecting how an individual user perceived and analyzed this phenomenon over time.
**During the Phase 2 (Fine-grained) analysis, states of the Info display that are visually indistinguishable were separated by tracing their arrival paths and subsequent behaviors, and then consolidated into the Info-State Classification.**

For the current interpretation of the issue, readers should refer first to the mechanism via state transition diagram, insights documents, support confirmations, and post-publication-updates.

For the underlying test sequences and state labels, refer to the tables below.

### Phase 1: Definition A (Coarse-grained)
- [DA README with State Definition A (Coarse-grained Analysis)](./docs/DA/README.md)
<details><summary><i>Case A1, Case A2</i></summary>

 [**Case A1:** Schrödinger's Sisyphean Loop](./docs/DA/Case_A1_Schrodinger.md)
  This case records the initial observations that motivated the repository: half-press did not always restore Live View, and visually identical states could produce different outcomes depending on prior display history.

 [**Case A2:** Deterministic Loop: Immediate Transition from Default Settings](./docs/DA/Case_A2_Deterministic.md)
  This case records how a minimal operation under factory-default settings can transition the camera into persistent Info-display behavior, and how subsequent customization can unintentionally disable simple recovery routes without warning.
</details>

### Phase 2: Definition B (Fine-grained)
- [DB README with State Definition B (Fine-grained Analysis) and Info-State Classification](./docs/DB/README.md)
<details><summary><i>Case B1, Case B2, Case B3</i></summary>

 [**Case B1:** The Shadow Double](./docs/DB/Case_B1_Shadow.md)
  This case examines multiple activation pathways into visually similar Info displays, including Display 5 as configured under [d19 Custom monitor shooting display] and non-Display 5 routes. It compares their behavior and identifies pathways that lead to persistent display states.

 [**Case B2:** In the Fray of the Focus](./docs/DB/Case_B2_Fray.md)
  While earlier cases focus mainly on pre-shooting display states, this case examines behavior during shooting operations. It records observations in which Info-display persistence remains active even during continuous shooting, depending on the display configuration.

 [**Case B3:** Cornering the Shadow: A Trace from the Past](./docs/DB/Case_B3_Cornering.md)
  This case investigates boundary conditions of the persistent Info behavior, including LCD activation thresholds, overlay routes, Display 5 ON/OFF differences, and cases where prior display history reappears through later recovery behavior.
</details>

---


## 3. Mechanism via State Transition Diagram

- [Mechanism via State Transition Diagram README](./Mechanism_via_State_Transition_Diagram/README.md)

---

## 4. Nikon Support Confirmation Notes
Operational confirmations on the actual device were obtained from Nikon Support in Japan out of practical necessity.
I am deeply grateful for their kind cooperation.

- [Nikon Support Confirmation Notes README](./Nikon_Support_Confirmation_Notes/README.md)
- [Nikon Support Confirmation Notes](./Nikon_Support_Confirmation_Notes/Nikon_Support_Confirmation_Notes.md)

---

## 5. Insights & Hypotheses
- [Insights & Hypotheses](./insights.md)
- [考察および仮説 (日本語版)](./insights_ja.md)
*A Japanese version of the Insights is also provided, because several aspects of this issue concern Nikon’s historical camera-design culture and may be better expressed in Japanese.*

---

## 6. Post-Publication Updates

The main report reflects the information available at the time of initial publication.

Any later Nikon support responses, additional model-specific confirmations, or follow-up analysis will be recorded separately in:

- [Post-Publication Updates](./post-publication-updates.md)

---

## 7. Visual Appendix

### Zf observation: Case B2
- [![Reference Video for Case B2](https://www.youtube.com/watch?v=Linzjau-Ucg)](https://www.youtube.com/watch?v=Linzjau-Ucg)

  *Note: This video does not completely reproduce the steps for Case B2.*

- ![Animated illustration of Case B2](./Case_B2_mov1.gif)
  
*Note: A short GIF clipped from the reference video showing the key steps for Case B2.*

### Supplementary Z9 Observation

A supplementary check using a particular Nikon Z9 showed the same core Display 5 (“Info”) behavior observed on the Nikon Z f.
<!-- The Info display could remain visible even during continuous shooting. -->

- [![Reference Video for a particular Z9](https://youtu.be/_l8WBW9vs6I)](https://youtu.be/_l8WBW9vs6I)

<!-- - ![Z9 burst shooting with Info display](./z9-burst-info.gif) -->

---

## Appendix: Reference Definitions

<a id="Appendix-State-Definitions-and-Refined-Info-State-Classification"></a>
### State Definitions (Definition B / Fine-grained) and Refined Info-State Classification

This document consolidates the current baseline state definitions and classification scheme. 
It pairs the fine-grained state definitions with the latest Info-state classification incorporating the **d19-response diagnostic dimension**.

- **[State Definitions (Definition B / Fine-grained) and Refined Info-State Classification](./definitions-and-refined-info-state-classification.md)**

> [!NOTE]
> When reviewing the observation records in **2. Structure of Observation Records** (*Phase 1: Definition A* and *Phase 2: Definition B*), please refer to the definitions provided in each phase's respective `README.md`. While the **Definition B (Fine-grained)** state definitions in Phase 2 are identical to those in this reference document, its Info-State Classification is an earlier, archived version.


---

<a id="Display-Control-Context-Notation"></a>
### Display Control Context Notation

Contexts are written in the following form:

`Context <MonitorMode>(<AutoSwitch>; DP1-4=<enabled displays>; DP5=<ON/OFF>)`
<details><summary><i> MonitorMode</i></summary>

>- `PV` = Prioritize viewfinder (1 or 2)
>- `AS` = Automatic display switch
>- `MO` = Monitor only
</details>

<details><summary><i> AutoSwitch</i></summary>

>- `O` = Automatic monitor display switch: On
>- `OD` = Automatic monitor display switch: On (when monitor docked)
>- `-` = Not applicable or not changed in this context
</details>

<details><summary><i> DP1-4, DP5</i></summary>

>- `DP1-4=1,2,3,4` means Display 1 through Display 4 are enabled in [d19 Custom monitor shooting display].
>- `DP1-4=1` means only Display 1 is enabled.
>- `DP1-4=none` means none of Display 2 through Display 4 is enabled (as Display 1 cannot be disabled).
>- `DP5=ON/OFF` indicates whether Display 5 (“Info”) is enabled.
 </details>

Examples:

- `Context AS(O; DP1-4=1,2,3,4; DP5=ON)` — This is the default setting.
- `Context PV(OD; DP1-4=1,2,3,4; DP5=ON)` — This context appears frequently throughout this document (`OD` was introduced in Firmware Ver. 3.00).


<a id="assessment-codes"></a>
### Assessment Codes

- **E** = Expected
- **N** = Not Expected
- **M** = Mechanically consistent, but operationally/semantically notable


The assessment labels used in this repository are primarily based on operational expectations historically associated with Nikon DSLR cameras, particularly the long-established behavior in which half-press immediately restores a shooting-ready state from the Info display.

These assessments therefore reflect practical shooting responsiveness and user-observable operational consistency, rather than assumptions regarding internal firmware implementation.

This repository does not assume that DSLR-era behavior necessarily represents the only correct design philosophy.

However, the currently observed Display 5 persistence behavior — including the inability to reliably exit via half-press in some contexts, as well as the continuous Info display observed during burst shooting operations in Case B2 — also appears open to discussion from the standpoint of shooting responsiveness and display-state consistency.

It is hoped that these observations may contribute to further discussion regarding the operational semantics of Display 5 ("Info") in Nikon Z-series cameras.

Furthermore, although I have found certain points that warrant revision during my verification and analysis, I have deliberately kept them as they are to respect the chronological flow of the observations.


---

## Disclaimer

This repository contains personal observations, analyses, and hypotheses concerning Display 5 (“Info”) behavior on Nikon Z-series cameras.

The investigation began with behavior observed on a specific Nikon Z f unit. Subsequently, several of the described sequences were confirmed by Nikon support on Nikon Z f, Z8, and Z9 under the specified test conditions.

However, the observations and interpretations presented here do not represent official Nikon specifications unless explicitly stated as such by Nikon. Nikon support confirmation of observed behavior should not be interpreted as a complete specification statement, nor does it necessarily imply that identical behavior occurs on all units, all firmware versions, or all Nikon Z-series models.

The hypotheses and explanatory models in this repository are the author’s own interpretations, intended to describe the observed behavior consistently. They are not claims about Nikon’s internal firmware implementation.

---

## License

Unless otherwise noted, the contents of this repository
are licensed under the Creative Commons
Attribution-NonCommercial 4.0 International License
(CC BY-NC 4.0).

See [LICENSE](./LICENSE.md) for details.

---

This repository is a work in progress and will be updated as additional observations are organized.
