## Branches
### dev
Latest development release. Should be tested and working.

### db
Hub for developing database features.

### kivy
Hub for developing Kivy features.

## Naming Conventions
Branches are named `component[-feature]`, e.g. the branch for developing the Kivy UI is called [`kivy`](#kivy), while the branch for implementing a spin-counter element for the Kivy UI is called `kivy-spincounter`.

Branches for features and projects that have been abandoned are prefixed with `abandoned`, e.g. `abandoned-wxpython`.

## Commit and Merging Practices
Once a particular feature is working, that branch is merged into the branch for the relevant component. When one or more changes to a feature are ready to go into the development version of the software, that component's branch will be merged into [`dev`](#dev). For example, after completing the Kivy spin-counter, merge [`kivy`](#kivy) ← `kivy-spincounter`, and after making use of the spin-counter in the UI, merge [`dev`](#dev) ← [`kivy`](#kivy).

## Hierarchical Workflow
The combination of this naming scheme and merginig policy creates a hierarchy of branches, like so:
- [`dev`](#dev)
  - [`db`](#db)
    - (db features)
  - [`kivy`](#kivy)
    - `kivy-spincounter`
    - (other kivy features)

Each layer of the hierarchy serves as a "hub" for developing projects and features further down the hierarchy. To add new features to the project, merges always flow up the hierarchy. To update a branch with work from another project or feature, merges always flow down the hierarchy.