# Model stable visible surfaces

## The room-view quality bar

Pick the visible feature that would make someone recognize this particular piece from across the room. Give that feature the right profile, depth and relationship to its supports. Preserve the measured envelope and the other large proportions. For a background accessory, its outline, opening and finish usually suffice. Honor a request for a measured blockout.

## Start from an existing piece

Use a specifically identified catalog or saved item directly. For a new reference, search by family once when an existing construction could save work. Inspect the strongest plausible match with `inspect_furniture_template`. If its structure fits, place or adapt it. If the family result offers no plausible match, build from the photo. Search My items when the user refers to a saved piece.

Use `add-blueprint` or `add-library` with the returned ID and revision for placement. Apply requested changes to the new copy in the same batch. For an editable import or a change beyond a template control, request `includeModel: true` on the inspection and preserve the matching parts and IDs. A fabric recolor on a multicolor model changes the named upholstery materials using `model-patch`. Keep the reference's dimension evidence.

## Reconstruct furniture from a reference

1. Choose the correct product variant and the view that best explains its form. Estimate internal proportions against a known measurement. Plan the complete candidate before calling a tool. Allocate parts to the defining feature, visible openings and attachments first. For displayed contents, preserve their placement and characteristic shapes where they can be distinguished at room scale.
2. Choose the simplest geometry that actually follows the surface. Crisp boards can stay square. A firm pad can use a `roundedBox` with a radius at most half its thickness. A continuous padded surface with an uneven profile needs a shaped mesh. Use a few profile rings or a low-resolution control cage for a changing contour. A hollow turned form needs a profile tracing the outside and returning down the inside. In `bufferMesh.geometry`, use flat numeric `positions` and triangle `indices`. Omit default transforms. Count groups and parts together against the 64-node budget.
3. Assign the observed base colors and finish to the relevant parts. Leave multicolor models tinted white overall. Use the room renderer for light and shadow. Keep openings deep and supports in contact. Separate adjoining wood, fabric, glass and metal where the photo shows them.
4. For a prominent custom piece, preview the **completed** model once at its intended dimensions. Align the first view with the source and read the other view for depth and contact. Identify padded parts with `softPartIds`. If the defining feature reads at room scale and the model is valid, use that candidate immediately. If you can point to a visible defect that changes recognition, correct it and check the revision. On validation errors, correct all reported issues together. For repeated errors in one construction, simplify that part using a supported representation. Preserve the usual placement, import or library review.

## Joints and visible surfaces

Give each exposed opaque patch one face. Butt cabinet panels against one another and fit shelves between uprights. For cladding, stop the backing at the underside of the finish. For inlays, split the face along the color boundary or use a material map. Preserve real contacts between separate objects. For a layered custom assembly, run `preview_furniture_model` at placed dimensions before submitting. Read `exposedSurfaces.overlaps` for part IDs and views. Trim the named joint, preview the revision at the same size, and confirm the joint still meets. If sampling exceeds its budget, preview the suspect assembly separately. For a saved item, read its model first and use a targeted `model-patch` for the confirmed defect. When diagnosing flicker on a saved model, inspect the suspect patch head-on and at a grazing angle at placed scale. Sample the patch interior on either side of a seam. If faces are clear and fine grain still shimmers across a whole board during orbit, report the material and view so the renderer’s texture filtering can be checked.
