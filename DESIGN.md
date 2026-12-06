# HDFC Capital Location Intelligence — Design System

## Visual direction

Pass 2 uses an editorial financial identity with architectural and cartographic detail. The marketing site combines warm white and paper surfaces with a confident HDFC red close, institutional navy map work, large serif headlines, and restrained sans-serif interface typography. Asymmetry and scale communicate hierarchy; cards appear only where they group real information or interactive choices.

Fraunces is retained for editorial display and major step titles. Manrope carries controls, labels, and body text. JetBrains Mono is used for coordinates, distances, references, and counts. The original HDFC Capital logo remains unchanged.

The site remains the existing static HTML, CSS, and vanilla JavaScript application. Presentation markup and styles may change while application IDs, event hooks, state transitions, mapping, registry data, and document processing remain the functional source of truth.

## Tokens

Canonical custom properties are in `design-system.css`; legacy component variables are aliased there so the existing implementation remains compatible.

- Brand red: `#A51F2D`; deep red: `#7F1825`; soft selected red: `#F9EDEF`.
- Institutional navy: `#10243E`; pale navy: `#EEF2F7`.
- White: `#FFFFFF`; cool grey: `#F6F7F9`; warm paper surfaces support editorial sections.
- Borders: `#E2E5EA`; soft divider: `#EEF0F3`.
- Text: navy ink `#10243E`, body `#263548`, secondary `#5D6877`, quiet `#8791A0`.
- Semantic states use accessible text with green, amber, and red surfaces; never color alone.
- Spacing follows 4px steps with 8px as the usual rhythm. Gutters respond from 20px to 56px.
- Controls use compact radii; open editorial surfaces and map panels avoid unnecessary rounded-card framing.
- Motion uses short 160–240ms interactions and restrained illustration movement. `prefers-reduced-motion` disables nonessential motion.
- Focus is a visible 2px HDFC red outline with offset. Floating map UI, sticky actions, dialogs, and toasts follow a consistent layering order.

## Page compositions

- **Navigation:** fixed, quiet corporate header with the preserved logo, considered spacing, visible active/future states, and a clear report action.
- **Hero:** copy and the existing isometric city occupy independent regions. The city and its callouts stay in the visual region and cannot cross the headline column. Geospatial callouts are illustrative.
- **Capabilities:** an asymmetric editorial bento grid assigns the large dark map to infrastructure; transfer timeline, parcel zoning, market chart, terrain contours, and the Atlas preview each have their own designed graphic. Visual examples are illustrative, not live property data. Atlas is a preview only.
- **Walkthrough and closing:** four product-shaped interface previews show the existing workflow. A deep red architectural CTA creates a clear close before the institutional footer.
- **Builder shell:** a shared prominent stepper and compact report brief support step-specific layouts. Location and boundary screens prioritize a broad map canvas and floating context. Property type choices use large, bespoke architectural SVGs. Report scope and review use structured rows and compact summaries.
- **Generation:** language describes configuring and assembling the selected document. No live title, legal, regulatory, or research checks are implied.
- **PDF viewer:** the report remains the visual focus in a neutral document workspace with efficient section/page navigation and understated controls. Source PDFs are not changed.
- **Feedback:** dialogs, alerts, empty and error states use the shared type, spacing, status colors, focus behavior, and existing recovery actions.

## Demonstration report fallback

Geographic matching remains the first resolution path and continues to use the existing radii and registry. In demonstration mode, valid coordinates without a same-type match resolve to a deterministic source report from the existing registry:

| Property category | Default source report ID |
| --- | --- |
| Land Holding (`land`) | `najafgarh` |
| Plot / Villa (`plot`) | `kalpataru` |
| Under Construction Apartment (`uc`) | `rivali-park` |
| Ready Apartment (`ready`) | `ashok-towers` |

The mapping is explicitly configured in `PF.config.demoFallback` in `index.html`, alongside an `enabled` switch. Set `enabled: false` to return to matching-only availability before production use. Do not use a report from another category. Fallback section availability, page ranges, and assembly metadata come from the selected existing registry entry.

The user's confirmed address, coordinates, selected boundary, and site label remain in location/site state. The source report and its resolution are separate (`state.report` and `state.reportResolution`); sample coordinates never replace the selected location. The interface and report viewer label generated output as an illustrative sample whose contents are not verified for the selected location. Source PDF contents remain untouched.

## Responsive and accessible behavior

Desktop layouts use broad editorial and map workspaces. At smaller widths, bento panels, walkthroughs, builder summaries, and controls reflow; location input modes and map actions remain discoverable. Maps retain visible attribution, and the sticky action bar keeps previous/continue controls reachable. Semantic buttons, labels, keyboard focus, selection state, validation text, and reduced motion are preserved or improved. Verify at 1920, 1440, 1280, 1024, 768, and 390 CSS pixels when browser tooling is available.

## Functionality preservation contract

The only business behavior changed in this pass is demonstration report fallback for valid unmatched locations, controlled by the configuration above. All other existing behavior remains authoritative: property taxonomy; Esri geocoding and reverse geocoding; Google Maps links; map pins and basemaps; Street View; matching engine and criteria; boundary geometry, validation, editing, area and GeoJSON; report section availability and recommendation; page counts; confirmation; PDF fetching/assembly/extraction; contents edits; numbering; thumbnails; zoom; download; and navigation/recovery. Explore Map and Atlas stay unavailable previews. Do not add external integrations or fabricate location-specific research. Do not modify registry facts, match radii, report PDFs, or PDF algorithms.

## Pass 3 visual refinement

The editorial hero remains split between copy and the city model. Its callout cards are constrained to the illustration region, render above the artwork fade, and retain a separate label identifying the model as illustrative. The eyebrow reads “Property & Location Intelligence · Pan India.” Capability widgets use one shared illustrative-data note and data-shaped examples: a five-entry title chain, a street and transit map, a parcel-based master plan, a five-year market chart, a contour model, and a clearly non-live Atlas conversation preview. Dates, names, prices, distances, zoning and terrain readings in these graphics are demonstration values, not verified property information.

The four walkthrough previews now mirror the actual type, map, section and PDF screens. Builder mode uses one HDFC Capital header with the original logo, Exit and the existing conditional workflow stepper. The compact Report Brief distributes property type, selected address, boundary status and report sections across the available width; it appears after the user has chosen a property type. Functional headings use Manrope. Editorial display headings continue to use Fraunces, and JetBrains Mono remains reserved for coordinates and compact technical values.

Location and boundary screens share a map-first workspace and matching navy drawing toolbar. The selected address is primary in its floating panel and also appears in the Report Brief. The optional boundary prompt describes recording an approximate outline and area; it does not claim the sample PDF analyzes drawn geometry. The application keeps its map resize observer so map dimensions are recalculated as workspace dimensions change. Sticky builder actions have reserved layout clearance.

The PDF workspace opens in fit-width mode, calculated from the rendered PDF page dimensions and available canvas width. Fit-page uses the smaller of available width and height ratios. Zoom in/out switches to a manual scale; resize and sidebar changes preserve that manual choice. Choosing a fit mode recalculates against the current canvas. Opening a different report returns to fit-width. Section navigation can be collapsed, download remains the primary action, and the viewer disclosure distinguishes the user's selected location from the source sample property.
