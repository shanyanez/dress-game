# Notes

This file keeps track of what has been done on the dress game and what comes next.

## Asked for by Nez

- Let people pick any color they like, in addition to the ready-made thread spools.
  Keep the spools, and add a way to choose a custom color (for example a spool you can
  dye any shade). It should fit the sewing-room look. (Done 2026-11-14, in the preview.)

- 2026-12-01: Nez wants it to feel more realistic and more like an actual game, with a much longer
  to-do list. Nez isn't happy with how the tops (bodices) look. Nez asked for more prints, a way to
  color bows one at a time or all together, and a cleaner, tidier set of controls. Nez pointed to the
  cozy sewing game "Dressmaker" for how much variety a game like this can have. Use it to see how
  many kinds of choices there are, but don't copy its look, names or screens. Its main ideas: you
  choose bodice, sleeves, collar and skirt separately, each piece can be a different fabric, there
  are five base cloths (cotton, linen, wool, silk, velvet), trims (buttons, bows, appliqué, lace) go
  anywhere, and the way pieces are cut (straight or on the bias) shows in the finished dress.
  (The list under "Next ideas" was rewritten for this.)

- 2026-12-03: Nez: when it spins the skirt looks like it has no weight; the way it bounces looks
  fake rather than having volume like a real dress. Wants realistic physics for each cloth.
  (Done the same day, in the preview.)

- 2026-12-03 (later): Nez liked the weight but wants the light cloths (lace, silk) to twirl like a
  princess in an animated film: still with weight, but really twirling. (Done the same day, in the preview.)

- 2026-12-03 (later): Nez asked for more layers under the skirt so it looks pretty while it twirls.
  First try not kept; see the Done list. Nez then picked sheer layers on the outside that swirl, sharing
  film twirl clips as the feeling to aim for (movement only; nothing copied from the costume). Done.

- 2026-12-03 (later): Nez tried the preview on a phone: the layers still looked empty, without
  ruffles, and asked for a way to choose more layers. (Done the same day, in the preview.)

- 2026-12-03 (evening): Nez sent a recording where the dress looked like a flat pink blob from above, and
  said it needs a new approach. Nez shared pictures from a cozy dressmaking game as the feel to aim for
  (rich pieces, trims, decorations; ideas only, nothing copied), and agreed to: drop the real cloth
  simulation for shaped skirts with an animated twirl; a plain backdrop the player can choose (plain
  colors, gradients, her own colors, or a photo from the phone). It's for a friend who can't install
  apps or play complicated games. Nez will publish it if it works, or keep the old one if not.

- 2026-12-03 (night): Nez shared a write-up about how the cozy dressmaking game was made. Useful
  lessons for us (ideas only; nothing of theirs copied): they deliberately don't simulate cloth (same
  choice as v2); they use stylised materials and effects to suggest each fabric (sequin sparkle) rather
  than photorealism; a dress is chosen from separate pieces (bodice, sleeves, collar, skirt) in a
  sketchbook; decorations are buttons, bows, appliqué and lace; paper dolls inspired it. Their shop,
  customers, money, cutting puzzle and sewing-accuracy game are not for us: this is a free dressmaking
  toy for a friend who doesn't play games, so every choice should be one tap.

## Done

- 2026-11-12: You can now color the bodice, skirt and trim separately. Small tags above the
  spools choose which part the next color lands on. Checked in a test render (blue skirt,
  plum bodice, gold trim). This is in the preview copy (next/index.html), not the live page yet.
- 2026-11-14: Added a "dye your own" spool at the end of the thread rack. It starts as plain
  undyed cotton with a little drop of dye drawn on it; tapping it opens the phone's or computer's
  own color picker, and the spool takes on that shade and throws it at whichever part is chosen.
  Checked in test renders on a desktop-sized and a phone-sized screen: a custom green landed on
  just the skirt and the gown still looks right. On phones the spool is at the far end of the
  rack, so you scroll the rack sideways to reach it (same as the last few spools already).
  Preview only, not live yet.
- 2026-11-16: Four necklines to choose from: Sweetheart (the original), Straight, V-neck and Boat neck.
  They are picked with little tissue-paper pattern pieces pinned down the left side, each cut in
  the shape of the bodice front with its neckline along the top. The ruffle follows whichever
  neckline is chosen, and colors already thrown on the bodice stay put when you switch. Checked in
  test renders (V-neck and Boat neck up close, and a phone-sized screen, where the patterns sit
  small on the wall to the left of the dress). Preview only, not live yet.
- 2026-11-16 (later, Nez asked for it right away): Sleeves or straps. A second column of pattern
  pieces next to the necklines: Bare, Straps (thin ribbons over the shoulders that tuck under the
  bodice front and back) and Puff sleeves (gathered puffs sitting just off the shoulder, since the
  form has no arms). They're cut from the same cloth as the bodice and take the bodice's color.
  Checked in test renders: straps and puffs up close, V-neck with straps in velvet, and puffs on a
  phone-sized screen. Preview only, not live yet.

- 2026-11-17: Skirt shapes. A third column of pattern pieces (little flat skirt panels) picks
  Ball gown (the original), A-line (straight sides that flare evenly to the floor) and Tea length
  (a shorter, softer bell that stops at mid-calf). Underneath, each one changes the hoops the cloth
  hangs on and how long the cloth is cut; when you switch, the skirt gets a quick shake so it falls
  fresh over the new shape instead of landing in crumpled flaps. Checked in test renders: all three
  shapes in satin, the A-line in velvet from the side, tea length in tulle on a phone-sized screen,
  and clicking from A-line to tea length to ball gown in a live browser with no errors.
  Preview only, not live yet.

- 2026-11-19: Fabric prints. A row of little carved wooden printing blocks sits under the fabric
  samples (on phones they stand in a column at the top right): Plain, Stripes, Dots and Florals.
  The print is stamped over whatever color the cloth is dyed, so it always takes on the dress's own
  shade: stripes are a darker band with cream threads either side (ticking), dots are cream polka
  dots, and florals are small cream flowers with dark hearts and leaves. It goes on the bodice,
  skirt, straps and sleeves; the trim stays plain. The skirt is now laid out as 16 tall panels for
  the print, like a real gown, so the print runs straight down each panel instead of twisting round
  the skirt (stripes meet in soft chevrons at the seams). The plain dress looks the same as before.
  Checked in test renders: dots and florals on the ball gown, stripes on the A-line from the side,
  florals on velvet with puff sleeves, dots on a phone-sized screen, and clicking through the blocks,
  skirts and cloths in a live browser with no errors. Preview only, not live yet.

- 2026-11-21: Bows, the first decoration. Two new notions sit under the sewing buttons (on phones,
  under the printing blocks): a ribbon Bow and a seam ripper called Unpick. Pick up the bow and a tap
  on the dress ties a bow there instead of throwing color; tap the bow again to put it down. Unpick
  takes all the bows off. Bows are cream satin, the same ribbon as the waist sash, so they go with
  any color. Each bow is tied to its spot on the cloth, so it swings with the skirt when it twirls and
  stays put when the neckline or skirt shape changes. Checked in test renders (a row of bows on satin
  and velvet from the front, tulle A-line from the side, a phone-sized screen) and by clicking in a
  live browser (tie, twirl, unpick) with no errors. Preview only, not live yet.

- 2026-11-23: Cloth-covered buttons. A little card of buttons now sits between the Bow and the seam
  ripper. Pick it up and each tap on the dress sews on a small domed button (tap the card again to put
  it down; picking up the bow puts the buttons down and the other way round). The buttons are covered
  in the trim's cloth, so they always match the ruffle and change color whenever the trim is redyed.
  Like the bows, they ride along with the cloth when the skirt moves, and Unpick now takes off bows and
  buttons together. Checked in test renders (a row down the bodice front in satin and velvet up close,
  buttons and bows together from the side, a phone-sized screen) and by clicking in a live browser
  (sew buttons, switch to the bow, tie one) with no errors. Preview only, not live yet.

- 2026-11-25: Lace trim. A little card wound with scalloped lace sits between the Buttons and the seam
  ripper. Pick it up and a tap on the skirt lays a band of ivory lace all the way round at that height
  (a plain heading with eyelets, a fine net with a small flower in each scallop, and a picot edge). Tap a
  band again to take it off; Unpick takes off the lace along with the bows and buttons. Up to six bands.
  Each band is laid over the cloth every frame, so it folds and swings with the skirt and follows it when
  the skirt shape changes. Lace goes on the skirt only (the bodice already has its ruffle). Checked in test
  renders (a band halfway down and one at the hem in satin from the front, velvet with dots from the side,
  tulle A-line on a phone-sized screen) and by clicking in a live browser (pick up the lace, lay two bands,
  twirl, unpick) with no errors. Preview only, not live yet.

- 2026-11-25 (later, Nez asked for it): Real-feeling cloth, twirling by hand, and a sparkle trail.
  Nez shared a screen recording of a dress whose cloth looked real and asked for ours to feel like
  actual fabric instead of plastic. What the recording shows: layers of sheer cloth you see through to
  each other, long soft folds that wind into spirals as it spins, a hem that trails behind and flares,
  no hard white shine anywhere, and fine glitter. Ours looked like plastic mostly because of white
  shiny highlights and a clear-coat layer. Changes, all in the preview:
  - Every cloth now has a tiny woven surface (long threads on satin, uneven slubs on silk, a crinkle
    on chiffon, a pile on velvet), so light breaks up across it like real thread.
  - The soft glow on the cloth takes the dye's own color instead of white, and highlights are half
    tinted too. Satin glows in long soft bands along the folds; silk has a liquid shimmer; velvet is
    deep and dark face-on and glows a lighter shade of itself at the edges, with no shine.
  - Chiffon and tulle are more see-through face-on and turn thick and milky where they curve away,
    like real sheer layers. The clear-coat and the glitter on satin, silk and velvet are gone (tulle
    keeps its glitter, chiffon a hint).
  - Each cloth moves more like itself: chiffon floats and settles slowly, silk pours and catches the
    breeze, velvet and sequins swing heavily with their own weight.
  - Grab the dress and drag sideways to spin it by hand (mouse or finger); let go and it keeps turning
    and slows down. Dragging beside the dress still looks around the room. The Twirl button still works.
  - A trail of tiny soft twinkles (ivory, blush and pale blue) follows the mouse, or a finger while dragging.
  Checked in test renders side by side with the old version for satin, silk, chiffon, tulle, velvet and
  sequins, and in a live browser (hover trail, grab-and-fling spin) with no errors. Tulle is better but
  still flatter than the recording; a next step could be giving it real separate layers with their own folds.

- 2026-11-25 (later again, Nez asked: "ours looks flat and boring", with a second recording): Dimension.
  What made the recording's dress feel full and real, and ours flat: their hem stops at the floor so the
  skirt stays a round dome, while ours was cut long and a ring of cloth lay flat on the floor; their cloth
  is much wider than the hoops so it gathers into deep folds with shadow inside them; it puffs out right
  below the waist instead of starting as a cone; and its sheer layers move separately, trailing each
  other when it spins. Changes, all in the preview:
  - The ball gown is cut to just brush the floor (so the hem can swing up when it twirls) and the hoops
    puff out sooner below the waist, so the skirt is round and filled.
  - The cloth is cut a third to two thirds wider than the hoops, and the hoops are fluted more deeply,
    so the skirt hangs in deep folds.
  - The hollows between folds are shaded darker and the crests a touch lighter, worked out every frame,
    so the folds read even on plain satin and keep moving as it swings.
  - The layers under chiffon and tulle hang slightly turned from each other, so you see folds at
    different depths through the sheer cloth, and when it spins each layer trails further behind.
  Checked side by side with the old version (satin, tulle, velvet), A-line in silk, tea length in
  chiffon, tulle spinning on a phone-sized screen, and a live grab-and-fling in a browser with no
  errors. While it's flung hard the very bottom edge (the petticoat frill) gets a bit ragged for a
  moment before it settles; that could be smoothed next.

- 2026-11-27: Save a dress as a link. A brown-paper pattern envelope called Save sits with the notions,
  just before the seam ripper. Tapping it writes the whole dress into the page's link (after the #): the
  cloth, neckline, sleeves, skirt shape, print, the color on the bodice, skirt and trim (a spool's number,
  or the exact shade for a dyed or surprise color), and where every bow, button and band of lace sits. On
  a computer the link is copied, and a little stitched linen slip says so; on a phone the usual share sheet
  opens. Opening the link puts the dress back exactly, with Argue switched off so the saved colors stay
  put. Nothing is stored anywhere but the link itself. To make room on phones, the printing blocks now sit
  two by two in the top right, and the notions column starts higher, so it no longer runs into the fabric
  samples. Checked in a live browser: made a velvet V-neck with puff sleeves, dots, three colors, bows,
  buttons and lace, saved it, opened the link in a fresh tab and got the same dress (screenshots side by
  side), no errors; also a tulle A-line link on two phone-sized screens. Preview only, not live yet.

- 2026-11-29: Take a picture. A little portrait card (cream, with an oval window and a tiny gown sketched
  inside) sits with the notions between Save and the seam ripper, called Picture. Tapping it takes the
  next frame of the dress, crops it to an upright portrait round the dress, and mounts it on a cream
  card with a thin inked border and "The Dress That Can't Decide" written underneath, like an old
  cabinet photograph. The buttons and samples on the page aren't in the picture, just the dress in the
  attic. On a computer it downloads as my-dress.png and the linen slip says so; on a phone the share sheet
  opens so it can be saved to photos or sent. To fit the sixth notion on phones, the notions now sit two by
  two under the printing blocks. Checked: took a picture in a test browser and looked at the PNG (satin
  with bows and buttons; it came out well), and looked at a desktop screen and two phone sizes, no errors.
  Preview only, not live yet.

- 2026-12-01: A fix: the petticoat frill no longer goes ragged when the dress is flung. Before, each bit of
  the frill just carried on the way the last scrap of cloth above it pointed, so when the hem swung up
  hard some bits shot out sideways and the frill folded into jagged flaps. Now each bit goes the way its
  neighbors on either side go on average, droops a little under its own weight, and is always the same
  length, so the edge stays a soft wave. Checked in test renders while spinning (tulle from above, where
  a jagged flap showed before and doesn't now, satin from the front, chiffon on a phone-sized screen) and
  by grabbing and flinging the dress twice in a live browser with no errors. Preview only, not live yet.

- 2026-12-03: The bodice now looks sewn rather than like a smooth shell (the first step on Nez's
  "tops look real" list). It's cut from panels like a real fitted bodice: a centre front, side fronts,
  sides and backs, closed down the middle of the back. Each seam is a real small groove in the cloth
  with a strip of boning standing up beside it, the cloth eases out a little between seams so each
  panel reads as its own piece, the front seams curve out over the bust like princess seams, and two
  short darts take in the side fronts at the waist. The seams are shaded darker the same way the skirt
  folds are, so they show on plain satin and velvet as well as on prints. To make room for this the
  bodice is cut much finer than before; bows and buttons in links saved earlier still land in the same
  place. Tried a pointed waist at the centre front too, but the gathers of the skirt swallowed the tip
  and it only looked like a blunt block over the sash, so it was left out. Checked in test renders
  (velvet and satin close up from the front, side and back, silk florals V-neck with straps, a
  phone-sized screen with buttons down the front, and an old saved link with a bow) and in a live
  browser: tied a bow on the bodice, saved, opened the link, same dress, no errors. Preview only, not
  live yet.

- 2026-12-03 (later, Nez asked for it): Weight. Measured the old skirt first: at rest the cloth hung
  13% longer than it was cut and stretched 31% while spinning, like elastic, which is what made it
  bounce. Twirl also threw a skirt over a meter wide round faster than anyone could turn a real ball
  gown, and the hoops dragged the cloth round almost instantly, so it never lagged. Changes:
  - Every point of the skirt is tied to the waist straight above it and can't hang further away than
    the cloth in between, so it no longer stretches (about 3% now, from the folds). The skirts are cut
    a little longer to make up for it, so they still reach the floor and keep the same full shape.
  - Each cloth has a weight, from chiffon (lightest) to sequins (heaviest). Wobbles that aren't the
    whole skirt turning together die away, faster for heavy cloth, so it swings instead of jiggling.
    Up and down is left alone, so it still falls at full speed.
  - The petticoat can slip under the cloth, so the skirt lags when the form starts turning (the folds
    twist into spirals) and overruns it when the form slows.
  - The form and skirt pull on each other: a heavy skirt is slow to get going and carries the form on
    after you let go. Twirl is now a firm push for a moment instead of an instant spin, and spinning
    by hand tops out at a bit over a turn a second.
  Checked with numbers from the running simulation (form and skirt speed, hem height, stretch) for
  satin, velvet, chiffon and sequins, and with picture sequences of a twirl side by side with the old
  version: the hem now lifts gently and the folds wind round instead of the skirt flying out flat, and
  it settles back into the same full dome. Shake out and Breeze still work, all three skirt shapes look
  right at rest, no errors. Spinning by hand couldn't be tried in the test browser (too slow there,
  for the old version too). Preview only, not live yet.

- 2026-12-03 (later again, Nez asked for it): A proper twirl. The Twirl button is now a little dance:
  the form gets going and spins for a moment, then stops dead and holds still while the skirt carries
  on round, its folds winding into a spiral, and swishes back before settling. How fast it can be spun
  (by the button or by hand) depends on the cloth: velvet and sequins only a slow, stately turn;
  silk, lace and chiffon get going quicker and whirl faster, so the hem lifts to about knee height in
  a wide bell. Lace and silk were made a touch lighter, and light cloths keep their ripples a little
  longer. Checked with numbers from the running simulation (silk and velvet) and a twelve-frame picture
  sequence of a silk twirl: wide bell while spinning, a swirl of spiral folds after the stop, and back
  to the full dome, no errors. Preview only, not live yet.

- 2026-12-03 (tried, not kept): Petticoat layers under the skirt. Built three tiers of gathered net
  hanging inside the hem that follow the skirt cloth and droop below it when it lifts. In test renders
  they never read as pretty frills: the camera always looks down on the dress and the hem only lifts
  so far, so all that showed were pale scraps at the edge (and a stiff pale band through lace). Not
  put in the preview. Ideas that might work better: let the hem lift higher on light cloths so there's
  more to see underneath; make the visible frill at the hem a proper ruffled flounce; or give silk and
  lace sheer overskirt layers on the outside that trail behind each other when it spins.

- 2026-12-03 (later still, Nez picked this): Sheer overskirts that swirl. Silk, lace and chiffon gowns now
  have two layers of sheer cloth over the skirt, dyed with it but paler, each a little further out and
  turned a little from the one beneath, so the folds don't line up and you see layer over layer, with the
  hems spreading on the floor one beyond the other. When the dress spins they trail behind, the outer one
  most and more at the hem than at the waist, so they wind round in a spiral; when it stops they catch up
  a moment later. They share the skirt's cloth and are twisted while drawing, so they cost almost nothing
  on phones. Satin, velvet, sequins, pleats and tulle look as before. Checked in test renders (silk at
  rest, mid-twirl and just after the stop; lace mid-twirl; chiffon; satin unchanged; a phone-sized screen),
  no errors. Small white flaps of the hem frill show for a moment during a fast spin; they were there
  before too and could be smoothed next.

- 2026-12-03 (evening, Nez asked for it): A Layers choice. A fourth pattern piece under the skirt
  shapes (three scalloped hems laid over each other) goes None, A few, Lots each tap, for every cloth,
  and is saved in the dress link. Lots (the new default) is five sheer layers over the skirt, dyed with
  it, deeper inside and paler outside; each is a little further out, turned a little, and cut a little
  shorter so you see hem after hem. Each hem is a soft ruffle that ripples round slowly, and opens out
  and flutters when the dress spins; the layers trail and wind round in a spiral and catch up after the
  stop. This replaces the two silk/lace/chiffon overskirts from earlier today. Checked in test renders
  (satin at rest and mid-twirl, silk mid-twirl, close-ups of the hem, a phone-sized screen) and in a live
  browser: tapped through None, A few and Lots on velvet, saved a link with "A few", twirled, no errors.
  Preview only, not live yet.

- 2026-12-03 (evening): A new version, built from scratch, at v2/index.html (its own test page; the
  live page and next/ are untouched). What's in it:
  - A proper dress form measured like a real one (hips, waist, bust, wide shallow shoulders, neck) on a
    brass pole. The bodice is fitted to it with the panel seams and boning; four necklines.
  - Skirts are shaped on purpose instead of simulated: Ball gown, A-line, Mermaid, each drawn as its
    outline from the side, with hand-gathered-looking folds shaded dark in the hollows. Switching eases
    from one shape to the other.
  - The twirl is worked out from a few rules: bands of cloth down the skirt are tied by springs, so the
    hem lags and the folds wind into a spiral, then swings past and back when it stops; the hem flares and
    lifts with speed. Weight per cloth changes how it moves. Drag the dress to spin it by hand.
  - A ruffled petticoat underneath shows when the hem lifts; a gathered ruffle finishes the hem; sheer
    layers (None, A few, Lots) with ruffled hems trail round when it spins.
  - Eight cloths (satin, silk, taffeta, velvet, chiffon, tulle, lace, sequins), colors per part (whole
    dress, bodice, skirt, layers, trim) with a mix-your-own spool.
  - Backdrops: plain colors, soft fades, your own two colors, or a photo from the phone (it stays on the
    phone). The floor is invisible except for the dress's shadow.
  - Controls live in a sewing box along the bottom with four drawers (Shape, Cloth, Color, Backdrop), one
    open at a time, so nothing covers the dress; the camera is fixed a little low, like a gown photo.
  Checked in test renders on a computer and a phone-sized screen, a twirl frame by frame (silk, satin with
  lots of layers), every drawer clicked through, mermaid and A-line, no errors.
  Not yet carried over from the old version: bows, buttons, lace bands, prints, sleeves and straps,
  save-as-link, take-a-picture.

- 2026-12-03 (night, Nez spotted it): v2 fix: the white petticoat sometimes showed through the skirt
  mid-twirl, because it moved on its own and its folds drifted out through the skirt's. Now it copies
  the skirt point for point, tucked inside and lifting only half as far, so it can only show below a
  lifted hem. Checked a taffeta twirl at six moments: no white through the skirt, froth under the hem.

- 2026-12-05: v2 can save a dress as a link. A small brown-paper pattern envelope sits under the Twirl
  button, called Save. Tapping it writes the dress into the link after the #: the cloth, skirt shape,
  neckline, sheer layers, the color of the bodice, skirt, layers and trim, and the backdrop (plain, fade
  or your own two colors; a photo from the phone can't fit in a link, so the slip says it's left out).
  On a computer the link is copied and a little stitched linen slip says so; on a phone the share sheet
  opens. Opening the link brings the same dress back. Checked in a test browser: made a velvet mermaid
  with a V-neck, lots of layers, plum bodice, wine skirt, champagne trim on the Sea glass fade, saved,
  opened the copied link in a new tab and got the same dress (screenshots side by side); also a
  your-own-colors backdrop, and a silk ball gown link on a phone-sized screen, no errors. Only in v2/, not live.

- 2026-12-07: v2 can take a picture. A little cream portrait card with a gown sketched in its oval window
  sits under the Save envelope, called Picture. Tapping it crops the dress upright, paints the chosen
  backdrop behind it (plain color, soft fade, your own two colors, or the phone photo), and mounts it on a
  cream card with a thin inked line and "The Dress That Can't Decide" written underneath. On a computer it
  downloads as my-dress.png and the linen slip says so; on a phone the share sheet opens so it can go to
  photos. Checked in a test browser: took pictures of a velvet V-neck on Candlelight, satin on plain Blush,
  silk on Sea glass on a phone-sized screen, and taffeta on a photo backdrop, and looked at each PNG (they
  match the screen, the whole skirt fits), no errors. Only in v2/, not live.

- 2026-12-09: v2 has sleeves. A new "Sleeves" row in the Shape drawer, with tissue pattern pieces like the
  necklines: Bare, Puff (a gathered puff that sits on the shoulder and is pulled in to a narrow band),
  Off-shoulder (smaller puffs sitting lower, just off the shoulders under the neckline ruffle) and Bell (a
  soft flared sleeve that hangs from under the ruffle with a wavy hem). They are cut from the bodice's cloth
  and dye (sheer cloths make sheer sleeves), the gathers are shaded darker in their hollows, and each edge is
  finished with a thin band of the trim ribbon. The choice is saved in the dress link. Checked in test
  renders: each sleeve close up (puff on a sweetheart, off-shoulder on a straight neck, bell on a plum
  square neck), chiffon puffs on the whole gown, off-shoulder on a phone-sized screen, and a bell mid-twirl
  from the side; then clicked through all four in a test browser, saved a link, opened it in a new tab and
  got the same sleeves back, no errors. Sleeves turn with the form but don't swing on their own yet.
  Only in v2/, not live.

- 2026-12-11: v2 has a choice of neck edge. A new "Neck edge" row in the Shape drawer (little tissue bodice
  fronts with the trim drawn along the top): Ruffle (the gathered ruffle as before), Lace (a band of scalloped
  lace about 4 cm deep that hangs down over the bodice from a thin piped edge, dyed with the trim) and Pearls
  (a row of small ivory pearls with a soft sheen, threaded evenly along the piped edge however long the
  neckline is). Both follow whichever neckline is chosen, and the choice is saved in the dress link. Checked in
  test renders: lace and pearls close up on the sweetheart, champagne lace on a plum velvet V-neck, pearls on a
  straight neck with off-shoulder sleeves from the side, lace on the whole silk gown, and pearls with puff
  sleeves on a phone-sized screen; then clicked through all three in a test browser, changed the neckline,
  saved, and the link carried the pearls, no errors. Only in v2/, not live.

- 2026-12-13: v2 has a choice of hem edge, to match the neck edge. A new "Hem edge" row in the Shape drawer
  (little tissue skirt panels with the trim drawn along the bottom): Ruffle (the gathered ruffle as before),
  Lace (a band of ivory lace about 9 cm deep laid over the bottom of the skirt, coming down to the hem in
  shallow scallops, dyed with the trim) and Pearls (a row of pearls a little bigger than the neck ones, sewn
  evenly just above the hem). Both are laid out again every frame from the skirt itself, so they ripple with
  the folds and swing out with the hem when it twirls. The choice is saved in the dress link. The lace took
  three tries: at first its little flowers showed as big white polka dots, and where it hung past the hem
  you saw the dark floor through it; now it stops at the hem and is a little denser, so from a step back it
  reads as a soft lace border. Checked in test renders: lace on the pink ball gown, pearls on the ball gown
  and on an A-line on a phone-sized screen, pearls mid-twirl; and clicked through all three in a test
  browser, twirled and saved (the link carried hem=pearls), no errors. Only in v2/, not live.

- 2026-12-15: v2's sleeve edges now match the neck edge, the way a real gown repeats its trim. With Ruffle, each
  sleeve ends in a small gathered ruffle that rolls out and down off the cuff; with Lace, a narrow band of the
  same scalloped lace hangs about 3 cm below it (scallops about 2 cm wide, as at the neck); with Pearls, a row of
  pearls runs round the cuff just above the edge. They follow the sleeve's own folds, take the trim's dye, and
  show only when there are sleeves. No new control: the "Neck edge" row is now called "Neck & cuffs", so one tap
  does both, and the saved link already carries it. Checked in test renders: lace on puff sleeves, pearls on
  plum velvet bell sleeves, ruffles on off-shoulder sleeves with a straight neck (close-ups of each), and in a
  test browser on a phone-sized screen: clicked through every sleeve and edge and dyed the trim champagne, no
  errors. Only in v2/, not live.

- 2026-12-17: v2's sleeves now move when the dress twirls. Each sleeve, with its edge trim, hangs from a hinge at
  the top of the arm: as the dress speeds up the sleeves flare out sideways and trail back a little in the air, and
  when the twirl stops they swing on past and settle back. Light cloths (chiffon, silk) swing further and float
  back slowly; velvet and sequins hardly move. They never swing in towards the bodice, and at rest they sit exactly
  where they did before. No new control; it happens on its own with Twirl or when spinning by hand. Checked in
  test renders: puff sleeves in silk at rest (same as before, pixel for pixel) and at six moments of a twirl,
  chiffon bell sleeves with lace cuffs and off-shoulder sleeves with pearls mid-twirl (still attached at the
  shoulder, nothing pokes through), no errors. Only in v2/, not live.

- 2026-12-19: v2 has tiered ruffles. A new "Tiers" row in the Shape drawer (little tissue skirt panels with a
  scalloped stitch line for each tier): None, Two or Three. Each tier is a deep gathered flounce cut from the
  skirt's own cloth and dye, sewn on round the skirt at one height and hanging down to where the next starts, so
  the skirt reads as layered flounces. Tight at the stitching with a little shadow under it, fanning into soft
  gathers at the bottom, whose edge waves gently. They're laid out from the skirt every frame, so they follow the
  skirt shape and swing round with it in a twirl. The choice is saved in the dress link. Checked in test renders:
  three tiers on the pink satin ball gown, green silk and plum velvet, two tiers mid-twirl in satin and chiffon
  (the twirl itself looks the same as before), three tiers on an A-line on a phone-sized screen; and clicked
  through all three in a test browser and saved (the link carried tiers=three), no errors. Only in v2/, not live.

- 2026-12-21: v2 has bows you sew on yourself, the first of the decorations. A new "Trims" drawer in the sewing
  box (between Color and Backdrop) with a little tissue card showing a pinned ribbon bow, and two tags to unpick
  "The last one" or "All of them". While that drawer is open, a quick tap on the bodice or skirt sews a bow there
  (dragging still spins the dress, and the drawer tells you so when it opens). Each bow is two loops with a soft
  crease, a knot and two tails with a V cut in their ends, tied from the trim ribbon so it takes the trim's dye;
  bows on the skirt are a bit bigger, always stand upright, sit over the tier flounces when there are tiers, and
  show clearly over the sheer layers. A bow remembers where on the cloth it was sewn, so it rides round with the
  skirt in a twirl, and the bows are saved in the dress link (up to 30). Checked in a test browser: tapped bows
  onto a rose satin and a plum velvet ball gown (close-up), twirled, saved, opened the link on a phone-sized
  screen and got the same bows back; also champagne bows on a sage silk gown with three tiers and puff sleeves,
  and unpicked the last one; no errors. Only in v2/, not live.

- 2026-12-23: v2's bows can be dyed one at a time or all together, as Nez asked on 2026-12-01. The Color drawer has
  two new tags next to Trim: "All bows" (pick a thread and every bow takes it, and so do bows sewn on later) and
  "One bow" (pick a thread, then tap a bow on the dress to dye just that one; the thread stays in hand, so you can
  go on to the next). A tap close to a bow is enough, since they're small under a finger. Until you dye them, bows
  still match the trim. The colors are saved in the dress link, and older links work as before. Checked in a test
  browser with simulated taps: four bows on a sage satin ball gown, all dyed champagne, then two dyed wine one by
  one; twirled, saved, and opened the link on a phone-sized screen with the same colors, no errors. On a phone
  the bows are quite small, and wine comes out rosier on the ribbon than on the spool because of the satin's
  glow. Only in v2/, not live.

- 2026-12-25: v2's bows come in three sizes. The Trims drawer now shows three tissue cards, Small, Medium (the
  same bow as before) and Grand; pick one, then tap the dress. The grand bow is nearly twice as wide, with long
  tails that wave a little as they fall, and it rests on top of the folds so they don't swallow its loops. Sizes
  are saved in the dress link, and older links open as before. It took three tries: at first a long tail sank into
  the skirt, then the tails looked stiff. Checked in test renders (satin, velvet with lots of layers, a silk A-line
  with three tiers, a chiffon mermaid, mid-twirl) and with simulated taps in a test browser: sewed all three sizes,
  saved, opened the link on a phone-sized screen and got the same dress, no errors. Still to tidy: on a ball gown,
  a grand bow sewn right at the waist has its tails hidden behind the top of the skirt. Only in v2/, not live.

- 2026-12-27: v2's bows at the waist now let their ribbon tails fall over the skirt. Before, on a full skirt, the
  tails vanished inside it. Now they're laid along the cloth from the knot down, part a little and wave gently, sit
  over the sheer layers and tiers, and swing round with the skirt in a twirl. A grand bow on the sash has tails
  about 25 cm long, medium 10 cm, small 6 cm. Bows lower on the skirt or higher on the bodice keep the tails they had.
  Dark ribbon glows less too, so ink looks navy and wine is a little deeper (wine still comes out rosier than
  its spool). Arching the ribbon across was tried and dropped: it made hard zigzags. Checked in test renders (satin and silk
  ball gowns, three tiers, an A-line with lots of layers, a velvet mermaid from the side, mid-twirl), and on a
  phone-sized screen with simulated taps: sewed two at the waist, unpicked one, saved, opened the link and got the
  same dress, no errors. No new control, and older links still open. Only in v2/, not live.

- 2026-12-29: v2 has ribbon roses. Two new cards in the Trims drawer, next to the bows: Rose (one rose with two
  leaves) and Posy (three roses of different sizes with five leaves). Pick one, then tap the bodice or skirt, the same
  as a bow. The petals sit in rings round a small bud, darker towards the middle; the leaves are always a dusty sage.
  Roses match the trim until you dye them, and they're saved in the dress link; older links still open. In the Color
  drawer, "All bows" is now "Bows & roses" and "One bow" is "Just one", since they dye both. It took a few tries: the
  centers had white chips (the skirt showing through between petals), and a posy on the sash sank into the skirt. Both
  are fixed. Checked in test renders (satin ball gown close up, wine, blush and pearl roses, a velvet A-line with three
  tiers) and on a phone-sized screen with simulated taps: sewed four, dyed one wine, saved, opened the link, got the
  same dress, unpicked; no errors. In the twirl pictures the roses were mostly round the side or back, so only part of
  that was seen. Only in v2/, not live.

- 2026-12-31: v2 has covered buttons. Two new cards in the Trims drawer, next to the roses: One, and Row of five (five
  buttons one under another with a single tap, like the front of a real gown; near an edge the row slides along to fit).
  Each is a small dome wrapped in the trim's ribbon with a thin rolled rim. They match the trim until dyed, ride round
  with the skirt, and are saved in the dress link; older links still open. Unpicking the last one takes a whole row off
  (after reopening a saved link the row is five single buttons, so they come off one at a time). In the Color drawer,
  "Bows & roses" is now "All trimmings". Up to 60 things can be sewn on now, instead of 30. At first the buttons stood
  off the skirt like little tins, so they were sewn down closer. Checked in test renders (satin close up, velvet with
  three tiers and lots of layers at rest and mid-twirl, a silk mermaid) and with simulated taps on a computer and a
  phone-sized screen: sewed rows and single ones, dyed one, saved, opened the link and got the same dress, unpicked;
  no errors. On tiers they still stand a little proud of the flounces. Only in v2/, not live.

- 2027-01-01: v2 has strings of pearls. Two new cards in the Trims drawer, next to the buttons: One swag (a single string
  hanging in a curve) and All round (ten swags in a ring right round the dress, sewn with one tap). They go on the bodice or
  the skirt, with smaller pearls on the bodice. Each string keeps its length, so when the skirt flares in a twirl the swags pull
  up shallower, then drop again; they bridge from fold to fold instead of sinking in. On the bodice they stay below the
  neckline, and move down if you pick a lower one. Pearls are ivory until dyed (All trimmings or Just one), and a tap anywhere
  along a string counts. A ring dyes and unpicks as one piece. Saved in the dress link; older links still open. Checked in test
  renders (satin and velvet ball gowns, three tiers, a velvet mermaid, a silk twirl at four moments, a close-up, a V-neck) and
  with simulated taps on a phone-sized screen: hung three, dyed one honey, saved, opened the link and got the same dress,
  unpicked; no errors. On tiers the strings stand a little off the flounces at the sides, and with puff sleeves the ring just
  touches the cuffs. Only in v2/, not live.

## Next ideas

### For the new version (v2), in order
1. (Save-as-link and take-a-picture are done.)
2. (Sleeves done 2026-12-09; they swing in a twirl since 2026-12-17.) Maybe later: long sleeves.
3. (Neck edge done 2026-12-11, hem edge 2026-12-13, sleeve edges 2026-12-15: ruffle, lace, pearls.) Still
   to do: maybe a lace hem that's a little more see-through close up (it reads as almost solid ivory from
   the usual distance). (Tiers done 2026-12-19.) Tiers could later get their own trim (a ribbon or lace
   edge on each) or alternate colors, and a mermaid with tiers only in its flare.
4. Decorations placed by tapping: bows done 2026-12-21 (Trims drawer), dyed one at a time or all
   together 2026-12-23, three sizes 2026-12-25, tails over the skirt at the waist 2026-12-27. Ribbon roses done
   2026-12-29, covered buttons 2026-12-31, strings of pearls 2027-01-01. Next: feathers.
   Small thing to tidy: a bow on the bodice can end up on the bare form if the neckline is changed to a lower one.
5. Overskirts: open-front, draped swags, tiers; color fades and prints.

### Older list (for the first version)

Roughly in order. One small step per run; the first few are what Nez is unhappy with now.

### Tops that look real (first: Nez isn't happy with them)
1. (Seams, boning, darts and seam shading done 2026-12-03.) Still to try: a pointed waist. It needs
   the skirt's top gathers to start a little lower at the front (or a narrower sash) so the point
   can lie over them instead of disappearing.
2. Bodice styles picked with pattern pieces like the necklines: Corset (laced up the back with a
   ribbon), Fitted (the current one, improved), Peplum (a short flared frill at the waist), Wrap
   (crossed fronts), Draped (soft gathers across the bust).
3. More necklines: Square, Off-shoulder (a wide band across the arms), Halter, High neck, Scoop.
4. Collars as their own choice: none, round (rounded points), pointed, standing ruffle, sailor-style
   square, high lace collar.
5. More sleeves: cap, flutter, short puff (improved), long fitted, bishop (full and gathered at the cuff),
   bell, and detachable off-the-arm puffs. Give the form simple shoulders so sleeves have something to
   sit on.
6. A back view worth looking at: lacing, a row of buttons, or a bow at the back.

### Cloth and prints
7. More prints for the printing blocks: gingham, tartan/plaid, pinstripe, houndstooth, small and large
   rose prints, scattered sprigs, toile-style scenes, damask, paisley, polka dots in two sizes,
   scallops, stars. Keep them all tinted by the chosen color.
8. Print just one part (bodice only, skirt only, trim) using the same part tags as the colors.
9. A second color for prints (the color of the dots or flowers, not just the cloth).
10. A different cloth for each part (e.g. velvet bodice with a tulle skirt), the way real gowns mix fabrics.
11. Everyday cloths too: cotton, linen, wool, organza, lace-over-satin. Each should move like itself.
12. Cut on the bias (prints go diagonal and the cloth drapes softer) as a choice.

### Skirt and silhouette
13. More skirts: mermaid, high-low hem, bubble, tiered/ruffled, slit, layered overskirt pulled up
    in swags.
14. A train, short or long, that trails behind on the floor.
15. Waist choices: natural waist, empire (high), dropped; sash styles (plain, wide with a bow at the
    back, none).
16. Pockets, because people love dresses with pockets.

### Decorations
17. Color bows one at a time or all at once: tap a bow with a spool to dye just that one; a small
    "all bows" tag dyes every bow together. Same for buttons and lace.
18. Bow sizes and kinds (small, big, long tails, velvet ribbon).
19. Appliqué: small cloth flowers, leaves, hearts or stars stitched on.
20. Embroidery: a short stitched border or flower spray along the hem, neckline or cuffs.
21. Scattered sequins or pearls (a light dusting, not neon glitter), and a pearl necklace for the form.
22. Undo the last decoration (not just unpick everything).

### Feeling like a real game
23. A cleaner layout (see below), then: a rail of finished dresses you have made, kept in the browser,
    that you can put back on the form or delete.
24. "Inspire me": the sketchbook draws a random but matching combination (cloth, cut, colors, trims).
25. Small sounds: a sewing machine run when a piece changes, scissors snip, a pin, cloth rustle on
    twirl, with a mute button. Off by default on first visit.
26. Gentle changes between choices (the bodice and sleeves fade or sew themselves in instead of popping).
27. A dressing screen or a little stand by the window to show off the finished dress in nicer light.

### Cleaner controls
28. Fewer things on screen at once. Group everything into a few drawers of a sewing box (Cloth,
    Cut, Color, Trims) along one edge; open one drawer at a time and close it to see the dress clearly.
    Keep the same attic look and the same inked, stitched style for the drawers' contents.
29. Shorten the garment label's instructions to one line, with a little "how to" tag that unfolds the rest.
30. On phones, the drawers sit along the bottom as one row and open upward; the dress stays in view.
31. Keep the four sewing buttons (Twirl, Shake out, Breeze, Argue) where they are; they're the toy part.

### Leftovers from earlier
32. A gentler change between necklines (it swaps instantly right now).
