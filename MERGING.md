# skin.p3i.estuary.pkscout.mod

The `pkscout-mod` branch carries `omega/skin.p3i.estuary.pkscout.mod`, which is upstream's
`omega/skin.p3i.estuary` renamed and with the changes from
https://github.com/lukefor/skin.estuary.pkscout.mod (branch `kodi21-avdvplus`)
merged in. `master` is a plain mirror of upstream.

One-time setup in a clone:

    git remote add upstream https://github.com/pannal/p3i_repo
    git remote add pkscout https://github.com/lukefor/skin.estuary.pkscout.mod
    git config merge.directoryRenames true
    git config alias.merge-p3i 'merge -X find-renames=15% upstream/master'

## New p3i release

    git fetch upstream
    git merge-p3i

The alias is `git merge -X find-renames=15% upstream/master`. The lower threshold
matters: `Home.xml` and `SkinSettings.xml` differ too much from upstream's for
git's default 50%, and a plain merge would report them as deleted.

Git follows the rename, so upstream's edits to `omega/skin.p3i.estuary` land in
`omega/skin.p3i.estuary.pkscout.mod`. Expect one conflict per release, on the
`<addon id=... version=...>` line of `addon.xml`: keep this skin's id and name,
and set the version to upstream's plus `.1`.

Do not restore `omega/skin.p3i.estuary` on this branch; the rename is what makes
the merge work.

## New changes in the pkscout mod

    git fetch pkscout
    git merge -X subtree=omega/skin.p3i.estuary.pkscout.mod pkscout/kodi21-avdvplus

`omega/zips` is left exactly as upstream has it, so it never conflicts. This
skin is not published there.
