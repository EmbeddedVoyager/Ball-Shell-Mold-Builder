# Ball Shell Mold Builder

A free script for Autodesk Fusion that makes 3D printable molds for pasting
paper ball shell hemispheres on a WASP. The free personal version of Fusion
is fine.

## [>>> CLICK HERE TO DOWNLOAD <<<](https://raw.githubusercontent.com/EmbeddedVoyager/Ball-Shell-Mold-Builder/main/BallShellMoldBuilder.zip)

Use that link. The green "Code" button and the "Source code" files will not
get you the script.

## What it does

Type in the mold OD and your layer height. You get three STL files: Top,
Bottom and Plug. Print them, glue the halves together, fill with sand or
kitty litter, glue in the plug and start wrapping.

- Any size that fits your printer
- No slicer supports needed, they are built in
- Halves slide together and snug up for gluing
- Fit can be adjusted if your printer runs tight or loose
- The full design opens in Fusion if you want to play with it

## How to use it

Unzip it and **read the README.txt inside**. It covers installing, printing,
test fitting and assembly. Do the 1 inch test print first!

## The fine print

- This is given away AS-IS. I don't offer help, print settings, custom
  changes or printing services.
- Change it all you want. If you do, take my name off of it and you own it.
- Please don't use it to make money beyond covering your costs to print a
  mold for a fellow member. This is for the fireworking community.

Enjoy!

-Ryan7777

## Full Text README from the .zip

BALL SHELL MOLD BUILDER for Autodesk Fusion (the free personal version of
Fusion is fine)

Type in a mold OD and layer height, get three STL files: Top, Bottom, Plug.
The mold OD is the INSIDE diameter of the paper hemisphere you want. You
will have to figure out how thick you want your paper hemisphere walls to be
in your WASP program settings. There is nothing for that in this script.


INSTALL (once)
1. Unzip it (Windows: right-click the zip, Extract All). Look for the
   innermost BallShellMoldBuilder folder, the one with the .manifest, .py
   and this README directly inside, and move it somewhere safe. That is the
   folder you need in the next steps. Keep everything in it together and
   don't rename anything. Don't delete or move it later or Fusion may not be
   able to find it!
2. In Fusion, open any design, then Utilities > Add-Ins > Scripts and
   Add-Ins.
3. Click + and choose "Script or add-in from device".
4. Pick the BallShellMoldBuilder folder, the one with the .py file directly
   inside it, from wherever you put it on your computer.

RUN
1. Utilities > Add-Ins > Scripts and Add-Ins > BallShellMoldBuilder > Run
   (Play button).
2. Enter the OD in INCHES. Click OK.
3. Enter the layer height you will slice at, in MM (0.08, 0.12, 0.2, etc).
   It sets up the built-in supports for you, so use the same number in your
   slicer. Changing layer height later? Run this script again in fusion.
4. It asks about the STANDARD FIT. Click YES. Only click NO if you already
   test printed and it did not fit. See FIT IS OFF? below.
5. Pick a folder to save the STLs. Done. The Fusion design can be closed
   without saving, or see below.

WANT TO PLAY WITH IT IN FUSION?
Please do! Save the design and hack on it to your heart's desire. It's a
good start if you have never used Fusion or CAD before, and there are lots
of forums and YouTube help out there. Everything is in the design, including
the ribs and snap-off rings. You can even cancel the STL save and make your
own:

1. Right-click a body (Top, Bottom or Plug) and choose Save As Mesh.
2. Use STL, Millimeter and High refinement. Low refinement can make the
   joint too tight to fit.
3. Do it for all three bodies.

The rings are joined to the Top and Bottom by four tiny posts, thinner than
a hair, so Fusion treats them as one piece. They are too thin for your
slicer to print, so the rings still peel off. Don't make them bigger!

PRINT
- Do a 1 inch test print first! See TEST THE FIT FIRST below.
- STLs are in millimeters and already turned the right way up. Don't rotate
  or scale them. Print one of each. Smaller mold parts may fit all in one
  print! Larger prints may only fit one part and the plug.
- Proven settings: 0.4 mm nozzle, 0.08 mm layers, ASA. I have not printed
  these in anything but ASA, so you are on your own with any other filament.
- Other layer heights should work, but you have to enter yours when you run
  the script.
- TURN SUPPORTS OFF for all three parts. Yes, really. See WHY NO SUPPORTS?
  below.
- Skip the brim if you can. It can fill in the gap next to the snap-off
  rings. If you have to use one, trim it out of the gap with an X-Acto knife
  before you peel the ring.
- Bigger molds have ribs inside the dome (4.5 in and up at 0.08 mm layers,
  smaller ones too with thicker layers). They are part of the mold: leave
  them in.
- Ignore slicer warnings about overhangs or floating areas.
- The inside of the crown may look a little rough. Nobody will see it and it
  should not affect the mold itself.
- Set the seam to Aligned or Back, NOT Random. That puts it in one line you
  can scrape off the lip and socket before gluing, if need be.

WHY NO SUPPORTS?
Because they are already built in. Your slicer doesn't know that, so it may
complain and want to fill the whole dome. Don't let it.

- The ribs are self-supporting. They grow out of the inside wall and lean in
  at about 45 degrees until they meet at the top. Each layer is held up by
  the one below it, so they never need to touch the bed. The openings in
  them are angled for the same reason.
- The ribs then hold up the top of the dome, where it gets too flat to print
  well on its own.
- The rest of the dome is steep enough to print by itself. If your mold is
  small and came out with no ribs, it doesn't need any.
- The two flat ledges, one on each half, are held up by the snap-off rings.

THE SNAP-OFF RINGS (there are two)
The Top and the Bottom each print with a thin loose ring holding up a small
ledge just off the bed. On the Top it is around the OUTSIDE of the lip. On
the Bottom it is INSIDE the rim, in the socket the lip slides into. Both
have to come out before the halves will go together.

1. Score around the ring where it meets the ledge with an X-Acto knife.
2. Grab the ring at the notch and peel it off.
3. Use the knife to clean up the ledge until it is flat. Leftover bits will
   keep the halves from closing.
4. Do the same on the other half.

Rings still stick too well? Open BallShellMoldBuilder.py (notepad works for
editing it) and change RING_EXTRA_LAYERS from 0 to 1. Ledges sagging? Change
it to -1. Save and run it again. It changes both rings.

TEST THE FIT FIRST
I strongly suggest printing only the first inch or so of a given mold, Top
and Bottom. Let each print run until it is about 1 inch tall, then stop it.
The joint prints first, so that is all you need. Peel the rings off both
halves, scrape the ledges flat and test fit the two pieces. This should save
you the time and filament of a full print that refuses to fit together. If
you have to force it, it is too tight.

FIT IS OFF?
Leave the fit alone unless you test printed it and it did not fit. Clean up
both ledges and the seam lines first, that may be all it is.

1. Run the script again with the same OD and layer height.
2. When it asks about the STANDARD FIT, click NO.
3. Too tight? Enter 2. That is 2 thousandths of an inch looser. Too loose?
   Enter -1.
4. Reprint the first inch of the Top only. The Bottom does not change.
5. Still tight? Run it again with 4, then 6. The number is always counted
   from the standard fit, not from your last try. It will take -5 to 10.
   Smaller molds can't go as tight, it will tell you if you go too far.

ASSEMBLE
1. Make sure both rings are out, then dry fit. The lip slides in easily,
   then snugs up at the end. Try the plug now too, so you know how it feels
   when it locks.
2. TIP: Fill the Bottom half BEFORE you join the halves. The fill hole is
   small and any funnel that fits it is going to be a pain to deal with, so
   this saves a lot of time. Use dry sand or kitty litter, tap it down and
   stop just below the ledge the lip sits on. Then clean every bit of dust
   off the lip and socket or the glue won't hold. Keep the Bottom sitting
   level and bring the Top down onto it.
3. Glue the lip (ABS dissolved in acetone, maybe conduit cement), push the
   halves fully together in one motion, let it cure.
   OR, using thin CA: join the halves dry FIRST, then wick it into the seam.
   Otherwise it will grab before you get them together. This may also be the
   easier way on the larger shells vs. fighting to get them closed.
   Printing in PLA or PETG? Use the CA. The ABS/acetone mix won't hold it.
4. Fill the rest through the hole. Tilt and tap as you go so it packs in
   behind the ribs. Tap it, top it off, and keep going until it won't take
   any more. Lock the plug in dry and shake it. If you hear anything move,
   it isn't full.
   Big molds get heavy! Mix the litter half and half with perlite to cut the
   weight. Always pack it full. A partly filled mold won't roll right.
5. Glue in the plug. See THE PLUG below.
6. Sand the seam and plug flush.

THE PLUG
The plug locks in with a twist. It has two lugs that drop through the slots
in the fill hole. When you turn it, the lugs ride up under the inside of the
shell and pull the plug down tight.

1. Clean any dust and grit off the hole and the plug with IPA. If litter is
   in the way of the lugs, scoop out just enough for the plug to turn.
2. Put glue on the angled sides of the plug, not on the lugs. Line up the
   lugs with the slots and drop it in.
3. Turn it clockwise with a coin or screwdriver, about a fifth of a turn,
   until it snugs up. Snug is enough, don't gorilla it.
   Using thin CA? Lock the plug in dry FIRST, then wick it in around the
   edge, same as the seam.

Yes, glue it even though it locks. The lock is there to hold the plug in
place while the glue dries. The glue is there so it can't work loose and
make a mess later.

Coin slot bother you, or making it hard to get the paper off the mold? Fill
it with glue, wood filler or whatever you have and sand it smooth.

Use the plug that came with that size mold. They look alike but they don't
swap between sizes.

WRAPPING UP
I recommend dusting talc on your balls and then hand wrapping with a single
layer of tape, gum side out, before wrapping on the WASP for best results.

FAQ
Q. Will you design and / or print something for me?
A. No, I will not print ball shell molds for you, even for payment. I don't
   have the time, mistakes happen and I will not eat the cost of misprints,
   etc. Don't ask!
   Check with your local 3D printing shops, Facebook Marketplace, a good
   friend or elsewhere for print to order services.

Q. Should I use ASA or what I normally use to print?
A. ASA can be hard to print and is prone to warping if you don't have an
   enclosed printer or know how to work with it. My settings are 260-265C
   nozzle, 100C bed, 60-65C actively heated enclosure. I use a very clean,
   textured PEI build plate, no glue. If any of that scares you, just use
   PLA or PETG. Be aware that they won't glue with the ABS / acetone slurry
   and won't be as resistant to heat or UV, and PLA can get brittle with
   age. But you can always just re-print if a mold sags or breaks.

Q. Great script! Do you care if I dig in and mess with things?
A. Feel free to change, edit or play with the Python script. Do not ask
   for my help with it! I do not have the time. Your favorite chatbot can
   probably help if fed the original script as a starting point. Please
   don't use my free script to make money. This is for the fireworking
   community and not to generate profit beyond covering your costs to
   print a mold for a fellow member. If you modify something, take my
   name off of it and you own it.

Q. HELP!?
A. This script is being given away AS-IS. DO NOT ask me for print settings
   or help beyond this README or to change things for you! I do not have time
   to troubleshoot and no two slicers, printers or filaments are the same.
   The major settings are there to tweak and test, and that's this whole
   fireworks hobby!
