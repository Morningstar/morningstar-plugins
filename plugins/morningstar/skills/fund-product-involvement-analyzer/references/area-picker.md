# Area picker (step 6)

Use this form when an inline widget tool with an elicitation module is available. Load that module first (for the Visualizer: `read_me` with module `elicitation`), silently, and follow its rules; this file only fixes the content.

## Rules

- Show all 28 areas, in the order of "Area selection list" in `product-involvement-areas.md`, as multi-select pills. Each pill's `data-value` is the exact area name, so answers map straight to the reference table.
- Preselect nothing. Do not set `aria-pressed` on any pill, and do not group or color areas by theme.
- Keep the two shortcuts in their own single-select group, after the areas.
- Add the share-class group only when step 1 left the share class unresolved, with one pill per candidate (`data-value` = the share class name as the id-lookup tool returned it). Leave it out otherwise.
- Add the thresholds field only for an exclusion-policy request.
- For the "Show me what's flagged first" follow-up, reuse this form with only the flagged areas as pills, each labelled with its company count (for example "Thermal Coal (TC) · 3 companies"), with no shortcut group, and the question "Which flagged areas should I report on?"
- Replace `[fund name]` with the resolved fund name. Keep the header SVG exactly as the elicitation module gives it.

## Template

```html
<form class="elicit">
  <div class="elicit-header">
    [header SVG from the elicitation module, byte-for-byte]
    <span>Product involvement details</span>
  </div>
  <div class="elicit-body">
  <div class="elicit-group">
  <label class="elicit-question">Which product involvement areas should I check for [fund name]?</label>
  <div class="elicit-pills" data-name="areas" data-multi="true">
    <button type="button" class="elicit-pill" data-value="Abortion">Abortion (AB)</button>
    <button type="button" class="elicit-pill" data-value="Adult Entertainment">Adult Entertainment (AE)</button>
    <button type="button" class="elicit-pill" data-value="Alcoholic Beverages">Alcoholic Beverages (AL)</button>
    <button type="button" class="elicit-pill" data-value="Animal Testing">Animal Testing (AT)</button>
    <button type="button" class="elicit-pill" data-value="Arctic Oil & Gas Exploration">Arctic Oil & Gas Exploration (AC)</button>
    <button type="button" class="elicit-pill" data-value="Cannabis">Cannabis (CB)</button>
    <button type="button" class="elicit-pill" data-value="Contraceptives">Contraceptives (CO)</button>
    <button type="button" class="elicit-pill" data-value="Controversial Weapons">Controversial Weapons (CW)</button>
    <button type="button" class="elicit-pill" data-value="Fur & Specialty Leather">Fur & Specialty Leather (FL)</button>
    <button type="button" class="elicit-pill" data-value="Gambling">Gambling (GB)</button>
    <button type="button" class="elicit-pill" data-value="Genetically Modified Plants & Seeds">Genetically Modified Plants & Seeds (GM)</button>
    <button type="button" class="elicit-pill" data-value="Human Embryonic Stem Cell & Fetal Tissue">Human Embryonic Stem Cell & Fetal Tissue (SC)</button>
    <button type="button" class="elicit-pill" data-value="Metallurgical Coal">Metallurgical Coal (ML)</button>
    <button type="button" class="elicit-pill" data-value="Military Contracting">Military Contracting (MC)</button>
    <button type="button" class="elicit-pill" data-value="Nuclear Power">Nuclear Power (NP)</button>
    <button type="button" class="elicit-pill" data-value="Oil and Gas">Oil and Gas (OG)</button>
    <button type="button" class="elicit-pill" data-value="Oil Sands">Oil Sands (OS)</button>
    <button type="button" class="elicit-pill" data-value="Palm Oil">Palm Oil (PM)</button>
    <button type="button" class="elicit-pill" data-value="Pesticides">Pesticides (PE)</button>
    <button type="button" class="elicit-pill" data-value="Pork Products">Pork Products (PP)</button>
    <button type="button" class="elicit-pill" data-value="Predatory Lending">Predatory Lending (PL)</button>
    <button type="button" class="elicit-pill" data-value="Private Prisons">Private Prisons (PS)</button>
    <button type="button" class="elicit-pill" data-value="Riot Control">Riot Control (RC)</button>
    <button type="button" class="elicit-pill" data-value="Shale Energy">Shale Energy (SE)</button>
    <button type="button" class="elicit-pill" data-value="Small Arms">Small Arms (FA)</button>
    <button type="button" class="elicit-pill" data-value="Thermal Coal">Thermal Coal (TC)</button>
    <button type="button" class="elicit-pill" data-value="Tobacco Products">Tobacco Products (TP)</button>
    <button type="button" class="elicit-pill" data-value="Whale Meat">Whale Meat (WM)</button>
  </div>
  </div>
  <div class="elicit-group">
  <label class="elicit-question">Or would you rather use a shortcut?</label>
  <div class="elicit-pills" data-name="shortcut" data-multi="false">
    <button type="button" class="elicit-pill" data-value="Check all 28 areas" style="border-radius:12px; padding:14px 16px; display:flex; gap:12px; align-items:flex-start; text-align:left; min-width:200px; box-shadow:0 1px 2px rgba(0,0,0,0.04)"><i class="ti ti-list-check" style="font-size:20px" aria-hidden="true"></i><span><span style="font-size:13px; font-weight:500">Check all 28 areas</span><br><span style="font-size:11px; color:var(--text-muted)">Report every flagged area</span></span></button>
    <button type="button" class="elicit-pill" data-value="Show me what's flagged first" style="border-radius:12px; padding:14px 16px; display:flex; gap:12px; align-items:flex-start; text-align:left; min-width:200px; box-shadow:0 1px 2px rgba(0,0,0,0.04)"><i class="ti ti-flag" style="font-size:20px" aria-hidden="true"></i><span><span style="font-size:13px; font-weight:500">Show me what's flagged first</span><br><span style="font-size:11px; color:var(--text-muted)">Screen, then choose</span></span></button>
  </div>
  </div>
  <!-- only if the share class is unresolved -->
  <div class="elicit-group">
  <label class="elicit-question">Which share class do you mean?</label>
  <div class="elicit-pills" data-name="share_class" data-multi="false">
    <button type="button" class="elicit-pill" data-value="[share class]">[share class]</button>
  </div>
  </div>
  <!-- only for an exclusion-policy request -->
  <div class="elicit-group">
  <label class="elicit-question">Any revenue thresholds for these areas?</label>
  <textarea class="elicit-textarea" data-name="thresholds" placeholder="Tobacco Products over 5%, Thermal Coal over 10%"></textarea>
  </div>
  </div>
  <div class="elicit-footer">
    <button type="button" class="elicit-skip">Skip</button>
    <button type="button" class="elicit-submit">Continue</button>
  </div>
</form>
```

Remove the two HTML comments and any group that does not apply before rendering; widget code must contain no comments.

## Reading the answer

The answer arrives as the user's next message on one line, for example:

`Product involvement details — Areas: Thermal Coal, Tobacco Products · Shortcut: Check all 28 areas · Share class: Admiral`

Read it with the rules under "Reading the answer" in step 6 of SKILL.md. `(Skipped the form — proceed with defaults)` means the user skipped: treat it as "Show me what's flagged first".
