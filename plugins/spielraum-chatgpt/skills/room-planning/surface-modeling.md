# Model stable visible surfaces

Give each visible patch of an opaque object one face. Two faces can have different materials and still occupy exactly the same plane. Orbiting then makes the colors switch as the depth buffer resolves the tie.

- **Rims and cladding.** Check the top, front and both end elevations. Stop the backing at the underside of the finish. Butt end panels against the adjacent boards. For a bathtub, trace the tiled rim around the opening and give its outside edge one continuous owner.
- **Patterns and inlays.** Use a material map or divide the surface along the color boundaries. Model concentric bands as annuli and fill the center once. For stripes, cut their outlines out of the backing and fill them with matching patches that share the boundary vertices. This also works for tile and grout.
- **Cabinet joints.** Set the base and top first. Fit uprights between them, shelves between uprights, and the back within its intended recess. Check front and rear faces wherever a shelf crosses a divider.
- **Floors and adjacent items.** Keep floor finishes disjoint and cover the slab only once. Preserve intentional support contacts such as feet resting on the floor. Inspect a joint from outside to distinguish a hidden mating face from two exposed faces at the same depth.
- **Verify the saved result.** Export precision and scaling can flatten a thin detail. Inspect the saved model at its placed dimensions. Check the suspect patch head-on and at a grazing angle, then orbit the local planner around it. If geometry inspection is available, cast rays through the interior of the patch and check for two frontmost opaque hits at the same depth. Sample on both sides of a seam to avoid counting its shared edge.
