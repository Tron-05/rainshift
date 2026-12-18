RAINSHIFT
Single-player simulation | Player guide and feature list
Game file: index.html

You are a courier working the night shift in a rainy cyberpunk town. Take
deliveries, buy food and earn enough for Room 27 at the No-Tell Motel.
You decide when to end the shift. There is no fixed final night.

START PLAYING
-------------

Open index.html in a modern browser with WebGL and JavaScript enabled.

  GitHub Pages    Open the published game URL. The HTML file contains
                  the whole game. You need a connection to load it.
  Offline         Download index.html and open it directly from your device.
                  No local server or internet connection is required.

To publish an update, replace index.html in your GitHub Pages publishing
folder and commit the change. After deployment, refresh the game page.
The repository's code viewer only displays the source.

Press a movement key or tap the game to start sound. Use the speaker
button if your browser is still waiting for an audio interaction.

All game code, images, fonts and audio generation are in the HTML file.
Gameplay runs entirely in the browser. No account, multiplayer connection,
AI service or game server is required. The Pay AI terminal and character
dialogue use local scripts. This readme is optional.

YOUR FIRST NIGHT
----------------

You start in Neon Market at 22:00 with ₡20, 100 energy and no active job.
The ₡ symbol represents in-game credits. Your first motel stay costs ₡90.

1. Follow the yellow diamond to Mika. Get within 3 meters and press E.
2. Choose Accept job. Your first job from Mika is a data chip for Jax.
3. Follow the new marker to Jax. Press E and choose Deliver to collect
   ₡56. Your balance is now ₡76 if you haven't spent anything.
4. Talk to Jax again for another job or return to Mika. You still need
   ₡14 for the room. Keep an extra ₡12 if you want ramen too.
5. Check in at the No-Tell Motel, find Room 27 and sleep when ready.

CONTROLS
--------

W / Up arrow        Move forward in the direction the camera faces.
S / Down arrow      Move backward.
A / Left arrow      Move left.
D / Right arrow     Move right.
Shift + movement    Run while you have energy.
Mouse drag          Turn the camera or look up and down.
E                   Talk or use the nearby object named in the prompt.
P                   See your portrait, night, deliveries, energy and cash.
H or ? button       Open help, view your portrait or reset the game.
M or speaker        Toggle sound.
Escape              Close a dialogue or menu.

You can also click the interaction prompt. Click or tap menu choices to
accept a job, deliver an item, order food, pay for a room or sleep.

On touch devices and narrow screens, hold the on-screen arrows to move.
Swipe the street or room view to look around. Hold Run while moving.
Tap Talk, Use or the action prompt. Open ? and choose My portrait to view
your courier without a keyboard.

FINDING YOUR WAY
----------------

The status display shows your credits, night number, energy bar and
single-player status. The clock advances with movement. Sleeping starts
the next night at 22:00. The clock alone does not end your shift.

The objective panel shows the next action, target distance, delivery
payout when applicable, rent and completed jobs. During a motel stay it
switches to key, room and checkout instructions.

The rotating minimap uses these symbols:

  White arrow        Your position and facing direction
  Yellow diamond     Current destination or direction to a distant target
  Cyan dots          Stationary residents and service points
  Orange bowl        White Dragon noodle bar
  House              No-Tell Motel payment terminal
  Pink dot indoors   Motel guest

Names and markers appear over nearby contacts. Distance is measured in
a straight line. If a building blocks the direct route, go around the
block. Indoors, the map changes to the hallway or Room 27 floor plan.

The five district labels are Neon Market, North Loop, South Block, West
Arcade and East Docks. The streets have building and obstacle collision.
The camera moves closer near walls. Many storefronts are scenery. Look
for the interaction prompt to see what you can use.

WORK AND CHARACTERS
-------------------

Five contacts offer and receive deliveries. Their usual locations are:

  Mika   Dispatcher   Neon Market, just ahead and left of the start
  Jax    Mechanic     East Docks, northeast of the starting point
  Rei    DJ           West Arcade
  Vera   Medic        East Docks, southeast of the starting point
  Ken    Broker       West Arcade, southwest of the starting point

Each offer identifies the item, recipient, approximate distance and pay.
You can close the offer without accepting. You carry one job at a time.
Talk to the named recipient and select Deliver to receive payment. Once
paid, you can ask that person for another job.

Cargo rotates through data chips, servo motors, mixer decks, batteries
and lens kits. The recipient varies with the contact, night and completed
job count. Pay is ₡32 plus the rounded value of 0.87 times the distance
in meters between the two contacts. Detours do not increase the fee.

There is no delivery countdown. You can eat or sleep with a job active.
A paid motel stay takes priority on the map. Once you check out, the
delivery marker returns if you still have a job.

ENERGY AND THE WHITE DRAGON
---------------------------

Walking and running spend energy. Running uses more energy per meter.
At zero energy you can still walk slowly and complete deliveries. You
cannot run again until you recover energy. Energy is capped at 100.

Find the orange bowl north of Neon Market in North Loop. Look for the
white dragon sign, lanterns, hanging menu boards and steam rising from
the pots. Sol, the night chef, works behind the counter.

  1. Approach one of the five stools from the street.
  2. Press E at the White Dragon prompt.
  3. Select Sit & eat. The meal costs ₡12 and restores up to 55 energy.

The camera moves in while your courier sits, lifts the chopsticks and
eats house ramen with roasted garlic broth, spring onions and a soft egg.
You return to the street automatically. You cannot buy a bowl at full
energy or with fewer than ₡12. Food is served at the counter only.

NO-TELL MOTEL
-------------

Look west of the starting street for the cyan NO-TELL MOTEL sign and red
entrance arch. The PAY HERE kiosk is on the left as you face the motel.

  1. Approach Pay AI and press E. The terminal quotes the current rate
     and shows any shortfall. Choose the payment option when you can afford it.
  2. Move right to the red arch and press E to enter.
  3. Walk down the second-floor hall. Look on the right for the cyan 27
     and its illuminated reader. Press E there to unlock the room.
  4. Explore as long as you like. Approach the red bed and press E, then
     choose Sleep to end the night.
  5. After waking, use the HALL door and follow EXIT back to the street.

The first stay costs ₡90. The rate increases by ₡10 each night until it
reaches ₡180 on Night 10. The price stays at ₡180 after that.

Payment gives you a key, so you can leave and return before sleeping
without another charge. Sleep plays a short rest sequence, restores energy
to 100 and advances the night. You can linger after waking. Once you
leave the room after sleep, the old key will no longer open it.

The hallway has amber lighting, numbered doors, wall readers, taped-off
rooms and a separate indoor map. Only Room 27 is available to enter.

ROOM 27 AND MOTEL GUESTS
------------------------

Room 27 has a red padded headboard, overhead light, patterned bedding,
a wash pod, shelves, lounge seating and a radio by the window.

  BED    Rest once per paid stay.
  POD    Use the wash pod for a mist message and sound effect.
  FM     Toggle Midnight FM 87.9 to change the room music.
  HALL   Return to the second-floor corridor.

Three guests have portraits, individual outfits and scripted dialogue.
Approach them and press E. Choose Tell me more for a second line.

  Velvet   Lounge singer     Outside the motel near the entrance
  Lux      Illusionist       In the second-floor hallway
  Sable    After-hours DJ    In Room 27

You can ask Sable for privacy. She leaves for the rest of that stay.
She also leaves when you sleep. A new paid stay resets that choice.

SIGHTS AND SOUND
----------------

The third-person world includes a night skyline, neon storefronts, hanging
signs, power lines, streetlights, crosswalks, animated rain, fog and wet
pavement reflections. There are 24 ambient pedestrians, some carrying
umbrellas. They walk through town independently of the job contacts.

The courier wears a yellow jacket and a glowing backpack. Characters
have modeled faces, individual hairstyles, clothing and accessories.
They turn, shift their weight and move their arms and legs as they walk.
Conversation portraits and the courier portrait show faces up close.

The game generates rain ambience, electronic music, footsteps, menu
tones and cues for payments, doors, meals and sleep. Rain is muffled
indoors. The game can temporarily lower rendering resolution during
movement when the frame rate drops.

SAVING, RESETTING AND TROUBLESHOOTING
-------------------------------------

The game automatically saves to browser local storage when available.
It records credits, energy, night, clock progress, completed jobs, active
delivery, position, camera direction, current area, room status and the
privacy choice. Stop moving and let any meal or sleep sequence finish
before closing the game.

The hosted game and the downloaded file have separate saves. Progress
does not transfer automatically between them. Reopen the same web address
or local file with the same browser profile to resume.

Moving or renaming the HTML, switching browsers, clearing browser data or using
private browsing can make a save unavailable. Copying the HTML alone
does not transfer your progress. There is no cloud save or account.

To start over, open H or ?, choose Reset game, then Erase save. This
clears the local Rainshift save and reloads the game.

If you see a message telling you to download Rainshift.html, an older
copy is running. Confirm that the published index.html is the updated
file, then hard-refresh with Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac).
If the 3D scene is blank, check that JavaScript and WebGL
are enabled. If an interaction is missing, move closer to the person,
stool, reader or door and check the action prompt. If the game reports
that local saving is unavailable, allow local storage in your browser.
