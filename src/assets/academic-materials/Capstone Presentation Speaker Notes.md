# Speaker Notes: Clairvoyance: Git Demystified

**Tyler Crowley** • MS Computer Science Capstone • Fri, Dec 4, 2026 @ 4:00 PM (2311 Jamrich Hall)

### Slide 1: Title Slide

* Welcome & introduce **Clairvoyance: Git Demystified** (cross-platform Git GUI + learning tool).

* Thank advisor **Dr. Andrew Poe** and NMU CS department.

### Slide 2: 01 / Motivation — Understanding Git's Invisible Model

* **2005 Linux roots:** Industry standard, steep learning curve.

* **Invisible mental model:** Hardest part isn't typing commands—it's visualizing staging, branches, and repo state.

* **Personal story:** Used Git as an over-engineered "save" button in undergrad.

* **Two goals:**

  1. Build the visual learning tool I wish I had.

  2. Teach myself **Rust** and full-stack desktop development outside the classroom.

### Slide 3: 02 / Core Concepts — Distributed Version Control Systems (VCS)

* **VCS comparison:**

  * *Local:* Single disk, no collaboration.

  * *Central:* Shared server, single point of failure.

  * *Distributed (Git):* Full history on both client and server—best of both worlds.

* **5 Core Git Pillars:** Working Dir → Staging Area → Commits → Branches → Merging.

### Slide 4: 03 / Requirements — Minimum Viable Product & Scope

* **4 MVP Pillars:**

  * *Repositories:* Open, initialize, explore trees.

  * *Files:* Status badges, view/edit UTF-8 & Markdown, stage, commit.

  * *Branches:* Create, switch, merge (with fast-forward detection).

  * *Visualizations & Guides:* Commit graph, contributor chart, built-in docs.

* **Nonfunctional goals:** Responsiveness, cross-platform support, filesystem safety.

### Slide 5: Section 02 — System Architecture & UI Design

* *Transition:* Now let's look under the hood at how it's built and designed.

### Slide 6: 04 / Design — Application Architecture & Interface

* **3-Layer Tauri 2 Stack:**

  * *Frontend:* HTML/CSS/TypeScript + Event Listeners → Tauri IPC.

  * *Backend:* **Rust** core (memory safety, serialized data).

  * *Machine:* `std::fs` (filesystem) + `git2-rs` / `libgit2` (Git operations).
 
* Lines of code written by language.

* Number of lines, with comments and documentations seperated.

* **4 UI Panels:**

  * *Repo Controls:* Header, branch/status counts, commit dialog.

  * *File Explorer:* Recursive tree, Lucide icons, status badges.

  * *Main Workspace:* Multi-format viewer/editor or Repo Overview.

  * *Built-In Git Guide:* Collapsible right sidebar (21 topics / 5 sections).

### Slide 7: 05 / Implementation — Speed, Safety & Ease of Use

* **Batch Status Querying:** Single hash-map lookup (`get_repository_statuses()`) instead of per-file queries.

* **Path Validation:** Checks file existence and keeps writes strictly inside repo bounds.

* **Multi-Format Rendering:** Native images, `pdf.js`, `docxjs`, Markdown toggle, UTF-8 editor.

* **Defensive Error Handling:** Rust `Result<T, String>` prevents crashes; surfaces clean UI warnings.

* **21 Guide Topics:** Walkthrough from *Getting Started* to *Branching* and *Collaboration*.

### Slide 8: 06 / Repository Overview — Interactive Commit Graph & Analytics

* **Repository Summary:** Total commits, branches, contributors, `HEAD` hash, clean/dirty state.

* **Local Branches:** One-click switch (blocks if uncommitted changes), create, fast-forward merge.

* **12-Week Activity Chart:** Weekly commits stacked by contributor.

* **6-Color Commit Graph:** Hardest feature to build (5 TS layout functions for lanes, coordinates, SVG curves); tested with `git-dummy`; expandable commit details.

### Slide 9: 07 / Reflection — Engineering Challenges & Lessons Learned

* **Mastering Rust Ownership:**

  * Transitioning from C# / .NET to compile-time ownership (no garbage collector).

  * **Book Analogy:**

    * *Read it to them:* `&` (immutable borrow)

    * *Let them borrow & write in it:* `&mut` (mutable borrow)

    * *Give them the book:* `=` (move ownership)

    * *Buy them their own copy:* `.clone()`

    * *Donate when done:* Falls out of scope (auto-dropped)

* **Managing Scope & Polish:**

  * Stopped CSS/formatting rabbit holes early using **unit-test checklists**.

  * Heavy reliance on Rust/Tauri docs improved code structure.

### Slide 10: 08 / What's Next — Future Development

* **Remote Repositories:** GitHub auth, `push`, `pull`, `fetch`.

* **Custom JSON Themes:** Expand early theme switcher beyond default dark mode.

* **Expanded Platforms:** Runs on Linux & Windows → verify macOS + Tauri iOS/Android builds.

### Slide 11: Thank You — Questions & Live Demo

* Open source on GitHub (`github.com/TylerCrowley/clairvoyance`) with full Rust/TS doc comments.

* Open floor for **Q&A** and transition to **Live Demo**.