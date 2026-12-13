# NeuroAtlas

**An interactive 3D atlas of the brain, spinal cord and spine.** I built it to study how a structure I can see in a textbook relates to a point on an MRI and to the rest of a pathway.

**[Open the live demo](https://neuroatlas-pearl.vercel.app/)** · [Download the 23-second demo · MP4, 6.4 MB](media/movement.mp4?raw=true) · [Engineering decisions](#engineering-decisions) · [Verification](#verification)

[![Three.js anatomy viewer with labelled lobes, cerebellum and brainstem, a searchable structure list and section controls](media/anatomy.png)](https://neuroatlas-pearl.vercel.app/)

## What happens when you move a finger?

[Open the movement at step 1](https://neuroatlas-pearl.vercel.app/#activity=2&step=0). Choose **Focus** to see the precentral gyrus, then **Overview** to see where it sits relative to the spinal cord. Press **Play** to follow six landmarks from the cortex through the brainstem and spinal cord to the ventral roots.

On a trackpad, swipe with two fingers to orbit and pinch to zoom. Hold **Option** on Mac or **Alt** on Windows and Linux while swiping to roll the view through 360°. Safari also supports a two-finger twist. Press **Home** to reset the anatomy view.

| Find the gyrus | Start the illustration | Follow the spinal tract |
| --- | --- | --- |
| ![Precentral gyrus identified on a colour-coded cortex](media/atlas.jpg) | ![The first step highlights the precentral gyri in orange](media/motor.jpg) | ![The fourth step highlights the lateral corticospinal tract](media/cord.jpg) |

The [short film](media/movement.mp4) uses the atlas geometry with a compact interface, edited timing and camera moves. The large image above shows the application itself. The sequence illustrates anatomy. It cannot show the timing of an individual movement or locate the neurons that control one finger.

## The hardest design decision

A click on a 3D model feels precise. It would be easy to carry that impression into the MRI viewer by dropping a crosshair on a similar-looking fold. The teaching meshes and the MRI template have no verified spatial alignment.

I made the transition explicit. **MRI example** opens a related region by name. The importer chooses a voxel inside the region, as close as possible to its geometric centre. This matters for curved structures where the centre can fall outside the region entirely.

Once inside the template, the student can keep the crosshair still and change maps. Three perpendicular slices and a volume share that point. The connectivity view uses the region at the cursor to rank structural neighbours. Its arcs represent group-average tractography counts. The illustrated movement sequence has its own authored order.

**Try the same point in two views.** [Open left CA1 on MRI](https://neuroatlas-pearl.vercel.app/#mri=-29,-21,-20) at X −29, Y −21, Z −20 mm. Switch between T1 and T2 and watch the crosshair stay in place. Choose **View connections** to [explore its neighbours](https://neuroatlas-pearl.vercel.app/#connectome=146) in the 414-region graph.

## Engineering decisions

| Problem | Implementation | Trade-off |
| --- | --- | --- |
| Keep a 1.68 million triangle model usable while rotating | Three.js uses a lighter set of meshes during demanding camera moves and detailed geometry at rest. A separate colour-coded render identifies visible surfaces for picking and labels. | Detail can change briefly during gestures. |
| Study without a server | A Node.js build packages the application, shaders, compressed geometry, fonts and scientific data into one HTML file. The browser decodes the scientific data when Studio needs it. | The offline file includes data even if the session only uses anatomy. |
| Keep tools and the viewer consistent | A Python importer checks coordinate grids and region ordering. JavaScript lookups feed the viewer, a command-line interface and six read-only Model Context Protocol tools. | Each interface must distinguish mesh IDs from atlas-specific region IDs. |
| Return to a useful view | Scene links encode the camera or MRI state in a URL fragment. Bookmarks stay in browser storage. | Recipients need a compatible build. A link contains no dataset. |

## Verification

Automated tests cover gesture handling, cut surfaces, search, study paths, coordinate conversion and the command-line and MCP interfaces. One test rotates the MRI volume by 90°, checks that the cursor still selects the same voxel at its new position, then undoes the rotation. The build also compares both packaged geometry buffers and the scientific data against their inputs.

One check I particularly care about runs through every labelled region in the three standard maps. It asks whether looking up the stored representative voxel returns the original region. Another checks that the 414 × 414 group matrix is symmetric with a zero diagonal. These tests catch data and indexing errors. Clinical accuracy and learning outcomes remain unvalidated.

## Scope and credits

This repository contains the case study and selected media. The standard web edition is available for noncommercial study. The source repository and optional Research layers remain private. The teaching model uses mirrored geometry for some pairs, illustrative surface details and schematic spinal pathways.

The screenshot, stills and film contain anatomy adapted from [Z-Anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy) by Gauthier Kervyn and contributors, including BodyParts3D by DBCLS and Brain for Blender by Anderson Winkler. I selected, resampled, shaded, labelled and animated the anatomy. The adapted anatomy visuals are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [Full upstream credits](https://docs.google.com/document/d/1peWW_7IiVgTTAwcI_auv38YSJ6qGWRuTMxzzhkRpXIk/edit) · [Movement reference](https://www.ncbi.nlm.nih.gov/books/NBK535423/)

The live demo uses [ICBM 2009c](https://www.templateflow.org/templates/MNI152NLin2009cAsym/), [Julich-Brain](https://doi.org/10.1126/science.abb4588), [Schaefer cortical parcels](https://doi.org/10.1093/cercor/bhx179), [MIAL thalamic nuclei](https://doi.org/10.1038/sdata.2018.270) and [structural connectivity from Domhof et al.](https://doi.org/10.1162/netn_a_00202). The public film shows the anatomy sequence only.
