# Recent independent projects — December 2026

These are selected, self-directed technical experiments and prototypes. The portfolio describes the work, its current evidence and its limitations. It does not contain employer/client source code, patient records, access credentials, private network addresses or third-party assets.

## 1. Local AI evaluation and homelab

**Status:** Hardware assembly and local model evaluation; distributed orchestration is a proposed next step.

**Problem:** Keep experimentation affordable while separating AI workloads from the main creative workstation.

**Approach**
- Assembled a separate Windows workstation with an Intel Xeon processor, 128 GB RAM and a 24 GB NVIDIA Tesla P40 for local inference.
- Evaluated quantized language models with structured coding and instruction-following exercises. Compared correctness, generation speed and GPU memory consumption.
- Designed a LAN-first division of work: main creative workstation, local AI worker and a lightweight coordination/queue service. The architecture is a plan, not a fully deployed cluster.
- Planned separate runtime environments and resource monitoring before adding more services.

**Evidence:** A tested 35B-class quantized model achieved 22/24 checks in one structural/code evaluation, compared with 16/24 for another local model. This is a small task-specific experiment; it is not a general benchmark, visual-quality score or independently replicated result.

**Skills demonstrated:** PC assembly, GPU resource management, Windows, local inference, testing, technical documentation and system architecture.

## 2. Appointment and participant workflow prototype

**Status:** Synthetic-data demonstration; not connected to a live clinical system.

**Problem:** Manual appointment confirmation and status updates can lead to duplicate reservations and unclear handoffs.

**Approach**
- Mapped intake, confirmation, availability checking and status reporting.
- Prototyped a browser-based workflow using fictional participants and sample records.
- Considered duplicate bookings, expired confirmations, permission boundaries and clear exception handling.
- Separated routine administrative updates from sensitive information and human review.

**Evidence:** A standalone demonstration and handoff package were prepared. Real-world deployment, security review, usability testing and effect on processing time have not been established.

**Skills demonstrated:** Requirements analysis, workflow design, UI prototyping, state management, privacy-aware design and documentation.

## 3. WHAT IF STUDIO — cinematic asset and QA workflow

**Status:** Independent creative production experiments; reusable animation prototype completed.

**Problem:** Repeated 3D production work can be difficult to reproduce when assets, timing, camera choices and revisions are inconsistent.

**Approach**
- Structured production into storyboard, reusable assets, animation, camera, render and QA stages.
- Built versioned asset deliverables and preview renders using Blender.
- Created a general character-action library with six non-combat actions: stand, walk, crouch, turn, rest and express concern.
- Tested the prototype on two character sizes and checked selected portions for geometry intersections and motion consistency.
- Documented a handoff so future iterations can be reviewed without overwriting earlier versions.

**Evidence:** The V7 prototype includes animation files, a short preview video, QA data and usage notes. Generalization to different body proportions and long action sequences remains an open validation task; this is an action library, not a trained motion model.

**Skills demonstrated:** Blender, Python-assisted production, versioning, technical QA, reproducible workflows and creative project coordination.

## Publication notes

Only generalized project descriptions and non-sensitive results are included here. Raw datasets, production credentials, proprietary client workflows and unpublished media are intentionally excluded.
