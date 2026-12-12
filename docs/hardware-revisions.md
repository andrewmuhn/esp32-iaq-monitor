# Releases and compatibility

Each annotated Git tag identifies a repository commit. Advance only the tag series for the item being released.

| Item | First tag example | When to tag |
| --- | --- | --- |
| PCB | `hw/rev-a` | Before ordering the first board, with Rev A on the silkscreen |
| Firmware | `fw/v0.1.0` | After testing a firmware release using semantic versioning |
| Enclosure | `mech/rev-a` | When releasing the first enclosure design |

Commit the reviewed source and update the table below before tagging. Check that the working tree is clean. Run only the command for the release being made.

```sh
git tag -a hw/rev-a -m "PCB Rev A"
git tag -a fw/v0.1.0 -m "Firmware v0.1.0"
git tag -a mech/rev-a -m "Enclosure Rev A"
```

Publish individual tags with `git push origin <tag>`. Attach Gerbers, drills, BOM, placement files, schematic PDF and STEP exports to the corresponding hardware release. Preserve ordered revisions and use a new letter for the next board design.

## Verified compatibility

| Hardware | Tested firmware tag | Enclosure revision | Notes |
| --- | --- | --- | --- |
| Breadboard | Pending | — | No tagged release yet |
