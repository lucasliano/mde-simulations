<!--
*** To avoid retyping too much info. Do a search and replace for the following:
*** repo_name, project_title, project_description, author_name, author_email@frba.utn.edu.ar
-->


<!-- PROJECT LOGO -->
<br />
<p align="center">
  <a href="https://github.com/UTN-BA-Sats/repo_name">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">project_title</h3>

  <p align="center">
    project_description
    <br />
    <a href="https://github.com/UTN-BA-Sats/repo_name/issues">Report Bug »</a>
</p>

<!-- ABOUT THE PROJECT -->
## About The Project

> [!IMPORTANT]
> Please read consciously the [Getting Started](#getting-started) and [Working as a team](#working-as-a-team) sections.


Here's a blank template to get started.

![product-screenshot]


<!-- GETTING STARTED -->
## Getting Started

To get a local copy up and running follow these simple steps.

1. Clone the repo **with SSH** and its submodules
   ```sh
   git clone git@github.com:UTN-BA-Sats/repo_name.git --recurse-submodules
   ```
> [!WARNING]
> You may encounter errors when cloning the project with HTTPS. If you don't know how to set up a SSH key, please read the following [instructions](https://docs.github.com/es/authentication/connecting-to-github-with-ssh).

2. Rename the altium project and the project folder, and update the readme file to match your needs.
3. Verify compiled libraries were correctly imported in the project. It should look like this:
![project-structure]
4. When an update to the `altium-lib` and/or `altium-templates` dependencies is available, run the following command:
   ```sh
   git submodule update
   ```
   Altium might require a restart to apply changes to the compiled libraries. If new compiled libraries were introduced in the updated version, they must be added manually to the Altium project.

<!-- Working as a team  -->
## Working as a team

The main goal of this repository is to unify the methodology for schematic and layout design, enabling parallel development as a team using Git. 

This allows tasks to be subdivided in a more organized manner, reducing project management overhead and increasing team efficiency. Additionally, it promotes the creation of reusable designs and improves design reliability through inheritance.


The methodology is based on several key pillars:
- Using [Git branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) to enable collaborative work on the project.
- Using `altium-lib` as a bulletproof library with usage inheritance.
- Creating self-explanatory schematics to avoid the need for external documentation.
- Using a spreadsheet to carry out a cross-review system before merging branches.


### Steps  
#### 1. Define System-Level Requirements

To kick off the project, the first step is to identify system-level development needs. This specification should contain all relevant details about the project. We recommend using the _MoSCoW_ method.

_MoSCoW_ is an acronym for:
- _Must have_: Essential requirements. The project cannot succeed without them.
- _Should have_: Important, but not critical. Highly desirable, but not mandatory for initial delivery.
- _Could have_: Optional features that may be included if time and resources permit.
- _Won’t have (for now)_: Requirements that are either postponed or excluded from this project phase.

Clearly stating what will *not* be included helps define the project scope and sets expectations across the team ✅

Common hardware design requirements include:
- Budget constraints ($$)
- PCB area
- PCB manufacturing process
- Available power
- Power buses voltages
- Ambient operating temperature (or vacuum conditions)
- Weight limitations
- Reliability needs (e.g., avoiding single points of failure, TMR, etc.)
- Electrical isolation or EMC shielding
- Component qualification
- Reprogrammability
- Internet connectivity and required bitrate

A peer review of these requirements should be conducted, and relevant subgroups (e.g., the mechanical team) must be consulted. 🤝

#### 2. Create a System-Level Block Diagram

Once the system is defined, it should be divided into subsystems, and their relationships should be represented in a block diagram. The project owner is responsible for defining the global system diagram, while each subsystem diagram should be delegated to the respective team member or group.

#### 3. Create the Work Breakdown Structure (WBS)

Each block in the subsystems diagram should correspond to a unit schematic sheet. These unit schematics represent the smallest task elements and should be assigned to individual team members. For instance, a block representing a temperature sensor may be divided into four unit tasks, all handled by the same person:

1. Component selection (and creation of symbols/footprints if needed)
2. Circuit simulation (if applicable)
3. Unit schematic design
4. Simplified layout design

Cross-review tasks should then be assigned to other team members. Finally, there will be integration and general tuning tasks, which must be handled centrally and cannot be performed in parallel. These steps will be explained later in more detail.

![edt]

#### 4. Set Up the Altium Project

This is where this repository comes in. A new GitHub repository should be created using this one as a template 📁

Then, create as many branches as there are team members. **Each member should only edit files they create within their own branch**. Maintaining the directory structure is key — it allows parallel development of both unit schematics and layouts. When it's time to merge everything, responsibilities must be centralized to one person, or team members should take turns in a coordinated fashion.

> [!IMPORTANT]  
> Note that some files will be edited by everyone — for example, files ending in `*.PrjPcb` and `*.PrjPcbStructure`. The strength of this methodology lies in the fact that these are human-readable files, making it possible to resolve merge conflicts.

The same applies to symbol and footprint libraries. Each member should maintain their own library, minimizing the creation of new symbols and footprints. Reuse existing components from the `altium-lib` compiled libraries whenever possible ♻️

Here’s an example of the project structure once implemented:

![project-structure-example]

For more on how to work with branches in Git, we recommend reading this [guide](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell). Below is a brief summary of useful commands:

Create new branch:
```sh
git checkout -b new-branch-name
```

List local branches:
```sh
git branch
```

Switch branch:
```sh
git checkout branch-name
```

Delete local branch:
```sh
git branch -D branch-name
```

We recommend resolving merges through a GitHub pull request. This will help ensure that merge conflicts appear only in human-readable files 🔍

#### 5. Create Reusable Unit Designs

Each schematic sheet should contain all necessary information to clearly explain the design decisions behind it. The schematic must be self-explanatory, including descriptions and annotations to aid understanding. This may include screenshots of datasheets, reference applications, or technical papers 📚

Below is an example of a temperature sensor schematic. Notice how the symbol has been designed to reflect the IC’s functionality, improving readability. Screenshots from the datasheet and an application report with layout suggestions were also included.

![schematic-example]

The same logic applies to the layout. For this step, a unified stack-up definition must be used.

#### 6. Peer Review

To streamline the review process, use a shared spreadsheet (e.g., Google Sheets) accessible to the entire team. This document does not need Git version control, as versioning will be managed manually by the team.

> [!CAUTION]  
> Santi/Manu, ¿podrán explicar acá lo que creas necesario sobre esta parte? Hagan un branch y PR.

The spreadsheet will be divided by schematic sheet. For each one, the **author** must list the initial review points (specific aspects that should be carefully checked) 📝

Take [this spreadsheet](https://docs.google.com/spreadsheets/d/1xIE58xYLYA4-Y1TukbyGMADb879rpwgXHUJ9SIIbZdo/edit?usp=sharing) as a template.

![review-spreadsheet]

Then, the reviewer should... _(Completar!)_

#### 7. Assemble the Subsystems

From this point on, the work must be centralized in a single branch. The responsible team member will integrate all unit schematics and combine the layouts into a single PCB.

The same applies to libraries, all new symbols and footprints must be consolidated into one shared library.

#### 8. Submit a Pull Request to `altium-lib`

Once the prototype has been built and verified, ensuring that the footprints used are valid, a pull request should be made to `altium-lib` to properly integrate the new symbols and footprints.

This step is essential to enable reuse and reduce the likelihood of future design errors through inheritance.


<!-- LICENSE -->
## License
Distributed under the MIT License. See `LICENSE` for more information.

<!-- CONTACT -->
## Contact

author_name - author_email@frba.utn.edu.ar

Project Link: [https://github.com/UTN-BA-Sats/repo_name](https://github.com/UTN-BA-Sats/repo_name)

<!-- ACKNOWLEDGEMENTS -->
## Acknowledgements

* []()
* []()
* []()


<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[product-screenshot]: images/screenshot.png
[project-structure]: images/project-structure.png
[schematic-example]: images/schematic-example.png
[edt]: images/edt.png
[project-structure-example]: images/project-structure-example.png
[review-spreadsheet]: images/review-spreadsheet.png
