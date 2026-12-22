# skin.p3i.estuary.mod

This branch is upstream's `omega/skin.p3i.estuary`, renamed, plus one commit:

- Movies and TV shows home pages get JellyCon rows modelled on the Jellyfin Roku
  app (`xml/Includes_JellyCon.xml`), and their menu items open JellyCon.
- TV opens the guide, always on All channels, without the channel group row and
  with channel logos.
- The TV home page shows only recently watched channels, in the same style as the
  JellyCon rows, and the TV menu item uses the guide icon.
- JellyCon episodes show only Play, Go to series and Go to season on the info screen.
  A button p3i adds there later needs `+ !$EXP[jellycon_episode]` in its visible param.
- The TV guide fits 15 channels, with wider names: shorter rows with the new/live and timer markers in
  front of the title, and a smaller details panel (episode next to the title, no
  genre, three description lines). Dates and times use the normal text colour.
- The TV guide's context menu leaves out Programme information, Find similar, Add
  timer and Navigate. With one entry left it runs at once; with none it plays the
  channel.
- The CoreELEC logo on the icon bar is a dim one-colour version (less burn-in risk).
- The Fullscreen button is hidden on the home menu (Back does the same).
- Rows not used here are switched off with `condition="false"` in `Home.xml`.

To take a new p3i release:

    git remote add upstream https://github.com/pannal/p3i_repo   # once
    git fetch upstream
    git merge upstream/master

Git follows the rename. Expect a conflict on the `<addon id=... version=...>` line
of `addon.xml` each time: keep this skin's id and name, take the new version plus
`.1`. If git asks about a new file's location, accept the `skin.p3i.estuary.mod` path
(`git add` it). `omega/zips` is untouched, so this skin is not published there.
