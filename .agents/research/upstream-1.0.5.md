# Taking upstream 1.0.4 and 1.0.5

Question: the fork last took upstream at 1.0.3 (`e78b27f`, 2026-11-14) and has 50 commits of its own
since that base. Upstream shipped 1.0.4 on 2026-11-22 and 1.0.5 on 2026-12-02. Is taking them worth
the merge? Investigated 2026-12-06 against `upstream/main` at `8f51f0d`. No code was changed; the
trial merge was done in a scratch worktree and thrown away.

## Where the two trees stand

| | Value |
|---|---|
| Merge base | `03452af`, upstream 1.0.3 |
| Upstream commits not in the fork | 2 (`Weltall 1.0.4`, `Weltall 1.0.5`) |
| Files upstream touched | 207, about 4,650 lines added |
| Files the fork touched since the base | 73 |
| Files both touched | 21 |
| `git merge upstream/main` | 9 files, 13 hunks in conflict |

## What the two releases bring

| Change | In | Matters here |
|---|---|---|
| **Original field camera** (Options → Camera): the game's own field views through play and cutscenes | 1.0.5 | yes, opt-in |
| **Save/load animation** (Options → Display): the memory-card bar and sounds, Off by default | 1.0.5 | yes, opt-in |
| **Disc folder** chooser (no-discs screen and Options → Saves), `discs.folder` in `Settings.txt` | 1.0.5 | yes, convenience |
| **Balance**: zero experience/gold, Deathblows by practice alone, **Battle rules** and **Arena rules** | 1.0.5 | yes, opt-in gameplay |
| Equip lists page with L1/R1; ammunition menu; card animation row | 1.0.5 | yes, small |
| Draw-list batching (`DrawListBatch`, `ScreenDrawList.usf` rules) replacing most of `DrawListRendering.cpp` | 1.0.5 | performance; the fork never touched those files |
| Many battle and battling fixes, with new oracle tests | 1.0.4, 1.0.5 | yes, correctness |
| **Portable** folder for settings and saves | 1.0.4 | optional |
| CRT filter rework (`Crt.usf`, `CrtRendering.cpp`) | 1.0.4 | yes if the CRT filter is used |
| New field script fixes, stop-at-doors, a Disc 2 movie fix, whole-file reads | 1.0.4 | yes, correctness |
| Field sprites standing up (not floor shadows) get their own object so a camera move turns only their origin | 1.0.5 | yes, and it collides with the fork's item 08 |
| Linux display modes, Android exit, RecompLauncher manifest, `-x64` release names | 1.0.4, 1.0.5 | mostly no |

## Conflicts

Cheap, resolved by keeping both sides:

- `Config/DefaultGame.ini`: the version.
- `README.md`: one hunk beside the fork's own lines.
- `Scripts/release.py` (2 hunks): keep the fork's suffixed `VERSION` and `configuration` argument,
  take upstream's `RELEASE_NAME` table.
- `MenuSettingsPages.cpp`: the Display row enum takes both the fork's three rows and upstream's
  `CardAnimation`; upstream's new `Hidden`/`RowIndex` must then be checked against
  `MenuSettingsPagesTests`, not just compiled.
- `FieldFrameRenderingTest.cpp`: test additions on both sides.

The work is in the field rendering, four files and seven hunks: `FieldFrameDraw.cpp`,
`FieldFrameGeometry.cpp`, `FieldPictureStretch.cpp`, `FieldSceneRendering.h`.

Upstream added `FFieldSceneDraw::FirstSpriteRow`: each character that is not a floor shadow
(`FFieldCharacterView::bOnFloor`, new) gets three object rows of its own, and the camera move
transforms only that object's origin, so a standing sprite keeps facing the screen. The fork's item 08
(`.agents/research/field-view-lag.md`) solved a neighbouring problem differently: every view-space quad
sits on one identity object, `Draw.ViewObject`; `MoveFieldSceneQuadView` blends that object's view;
and `FieldCharacterOffset` takes `Latest` so it returns only the character's own world movement.

Both fixes are about how the party's quads follow a moving camera, so the merge cannot keep both
sides line by line. It has to decide, for sprites on their own objects, whether the fork's view
blend still applies, and keep `FieldCharacterOffset`'s world-space offset from being added on top
of upstream's moved origin, which would double the turn: the judder item 08 fixed. The fork's
see-through holes and gear rows (`AddFieldSeeThroughHoles`, `AddGearObjects`) also move around the
same lines.

## Cost

- The six small conflicts take minutes. The field rendering takes about 2 to 4 hours with care, plus
  playing with the free camera to confirm the shadows and sprites still follow without judder.
- Verification after: `ctest` in `Tests/` (the expected count will rise: upstream added many tests),
  the editor's automation tests, a Development package with its check, and a walk in the play folder
  (see-through scenery, a message box, turning the free camera, a gear's shadow).

## Verdict

Merge, as a real merge commit, as with 1.0.3.

- Two releases bring a lot of correctness work (battle fixes with oracle tests, field script fixes)
  and opt-in features, and the draw-list batching lands in files the fork never touched.
- Only seven hunks are hard, and they sit where items 05, 07 and 08 live. Every further upstream
  release that touches field rendering makes them harder, because both sides keep reworking it.
- Cherry-picking would mean hand-porting the field rendering change anyway and leaving the next merge
  worse.

Decisions for the owner: whether the next release is `1.0.5-fork.1`, and whether to take upstream's
`-x64` release file names.

## Outcome

Merged as commit `6cb65cf` on 2026-12-06. The version is `1.0.5-fork.1`; `release.py` keeps the
fork's suffixed versions and `--configuration` and takes upstream's `-x64` file names.

The field rendering keeps both fixes:

- Upstream's standing sprites on their own objects (`FFieldSceneDraw::FirstSpriteRow`), so every move
  of the view moves their origins alone and they keep facing the screen.
- The fork's `FieldCharacterOffset(Character, Latest, Previous, Alpha)`, which returns only the
  character's own movement, now places those objects' origins as well as the floor shadows.
- The fork's `MoveFieldSceneQuadView` moves the identity (`Draw.ViewObject`: the floor shadows,
  particles and children's models) and now also every sprite object's origin, so the sprites ride
  the blended view as the shadows do, and nothing is turned twice.
- `AddGearObjects` comes before the characters, as upstream has it, so the sprites' rows come last.

The fork's flicker and sorting fixes (one-sided gear polygons left out per frame, gear parts sorted
by depth, shadows drawn against the depth buffer, a model always in front of its own floor shadow,
a gear's shadow under its feet) live in files upstream did not touch, apart from an Adreno 650 line
in `FieldSceneRendering.cpp`; they merged without conflict. Upstream did not fix the same flicker
in its own way.

One hidden collision fixed in the merge: upstream's new picture-only frame (a map loading under the
outgoing map's picture) clears the screen layer, so it now clears the fork's `MessageRange` too.

Verified on the merge: `ctest --preset windows` 2012 of 2037 pass, and the 25 aborts are all the
missing-data `SKIP` (six new upstream tests need Perfect Works' files;
`.agents/tests/expected-aborts.txt` is updated); the editor's automation tests 89 of 89, among them
new checks that `MoveFieldSceneQuadView` moves a standing sprite's origin, keeps it facing the
screen and turns its shadow with the floor.

Not verified by a test: how the party, its shadows and the see-through bubble look while the free
camera turns in the play folder. Upstream also added a cutscene watch to the presenter
(`CutsceneWatch`) beside the fork's own marking of the party outside cutscenes; they do not
conflict, but could become one later.
