# Plai: playground layouts in minutes, not days

![The Plai editor: six pieces of equipment with their safety zones; two overlapping zones are flagged red and the header shows 3 compliance issues](../images/plai/editor-2d.png)
*The 2D editor with demo data. Dashed boxes are each item's required safety zone; the red ones overlap, so the badge reports 3 compliance issues.*

- **What it is:** a browser-based SaaS tool that lets playground sales reps design a layout with a customer, preview it in 3D, and hand a clean file to the CAD team.
- **My role:** founder and product manager: discovery, scope, pricing, UX and every release. I built it with AI coding agents as the engineering team.
- **Timeline:** started Dec 2025. 22 tagged releases from Mar to Jun 2026 (v0.1 to v0.16), 166 commits.
- **Status:** the MVP works end to end. It was paused before launch, and the code is private (a walkthrough is available on request).

---

## The problem

Playground installation companies sell through reps who meet customers on site. A customer wants to see what their playground could look like, but the layout has to come from a CAD designer, and that takes **2 to 3 days**. The deal cools while everyone waits, and every revision restarts the clock.

The reps know the equipment and the customer. They just can't use CAD.

## Who it's for

| User | What they need |
|---|---|
| **Sales rep** | Build a credible layout in the meeting, show it in 3D and send a proposal the same day |
| **Their customer** | See the design without making an account |
| **CAD designer** | A starting file that fits their existing workflow, not a picture to redraw |
| **Company owner/admin** | Control the equipment catalog, the team and the branding |

## What I built

- **A drag-and-drop 2D editor:** place equipment from the company's catalog, with dimensions, snapping, undo and autosave.
- **A live 3D preview** using the manufacturers' real 3D models, plus a "Present to Client" mode with animated kids playing on the equipment, built for the moment the rep turns the laptop around.
- **Three ways out:** a branded PDF proposal, a read-only share link for the customer, and a **DXF file for AutoCAD**.
- **A safety compliance engine** that checks the layout against the U.S. playground safety standards (ASTM F1487 and CPSC Pub 325) as you build, and explains its reasoning.
- **Teams, roles and Stripe billing**, so each company gets its own catalog, members and subscription.
- **A 3D model pipeline** that converts the manufacturers' SketchUp files into web-ready models and thumbnails. A 7.6 MB model processes in about 9 seconds.

<p>
  <img src="../images/plai/editor-3d.jpg" width="49%" alt="The same layout in the 3D preview, with the overlapping safety zones in red">
  <img src="../images/plai/designs.png" width="49%" alt="The designs list, with draft, in-review and approved designs">
</p>

*Left: the same layout in 3D, with placeholder boxes standing in for manufacturer models. Right: a company's designs, from draft to approved.*

## Key product decisions

**1. Feed the CAD team instead of replacing it.**
The obvious pitch was "replace CAD." But installers already have CAD designers and trust their drawings. So Plai exports a DXF in which each piece of equipment is a labeled placeholder carrying its SKU. The CAD designer swaps in the real models and finishes the job. Plai removes the 2 to 3 day wait at the start of the sale without asking anyone to change their tools. That made it an easier yes for the buyer.

**2. Make safety compliance advisory, never blocking.**
Safety zones around equipment depend on the type of equipment and its fall height, and reps get them wrong. I made the app act like a certified playground safety inspector: it flags problems live in 2D and 3D, cites the handbook section, and suggests a fix. It **never stops you from placing equipment**, because real inspectors document problems rather than forbid layouts, and early sketches are messy on purpose. The one hard stop is at export: you acknowledge any open issues, and the file is stamped with the compliance result.

**3. Show the math.**
A compliance badge that says "fail" with no reason gets ignored or argued with. An "explain mode" shows exactly how each safety zone was calculated, with the handbook citation, and a methodology page documents every rule. For a product that judges someone's work, being able to see why it decided something builds the trust that keeps people using it.

![The CPSI Methodology page explaining that compliance is advisory, not blocking](../images/plai/cpsi-methodology.png)

**4. Price on the value moment.**
There are three tiers (Starter, Pro and Scale), with a 14-day trial and no card required. The **DXF export is the dividing line**: it's the hand-off that saves the CAD team days, so it sits in Pro. The planned paywall triggers on the 4th layout or the first DXF export, after the rep has already seen it work. The first 50 companies keep the beta price for life, to reward early adopters and create urgency.

**5. Remove the bottleneck in loading the catalog.**
The demo had to show each customer's own equipment in 3D. Most manufacturers ship their models as SketchUp files, which browsers can't display. Rather than convert files by hand for every customer, I added a background job that converts and thumbnails them automatically. That turned catalog setup from manual work into an upload.

![The equipment catalog: SKU, manufacturer, dimensions, safety type and price for each item](../images/plai/assets.png)

## How I worked

- **Written plan first:** features were specced and checked off in a written plan before any code. The pre-launch work was split into 8 prioritized workstreams (P0 to P2).
- **Small, frequent releases:** every version was tagged with release notes, so progress was visible and reversible.
- **A living product overview, a design system and a lessons log** kept the AI agents and me working from the same source of truth.
- **Built with a customer:** I scoped the MVP around an anchor customer, a playground installation company, and planned the launch around a demo with their own equipment.

## What I'd do differently

I shipped polish (3D scenery, animated kids, a full compliance engine) while the top-priority workstream, **getting it deployed and in the customer's hands**, was still unstarted. The software worked, but no rep ever used it on a real sales call. Next time I would ship a rough version to one real user in the first month and let their usage decide what to polish.

## Stack

React · Vite · HTML5 Canvas · Three.js (React Three Fiber) · FastAPI (Python) · PostgreSQL · Celery + Redis · Blender (headless) · Stripe · JWT auth
