RANGSEY & VINDA – E-INVITATION PACKAGE
=======================================
index.html   the invitation (what guests see)
guests.js    guest names behind the short links (replace it with the one downloaded from guests.html)
guests.html  your private tool – paste guest names, get one personal link per guest
(photos are already inside index.html)

STEP 1 – Fill in your details
  Open index.html in Notepad (or any text editor). At the top of the script you will find
  "EDIT YOUR WEDDING DETAILS HERE":
     time, venue, address, mapUrl, dressCode, programme, rsvp (telegram / whatsapp / phone), music
  Leave a line '' (empty) and it is simply hidden.
  If you fill rsvp.telegram / whatsapp / phone, the guest gets buttons "I will attend" / "Can't make it"
  that open a chat to you with a ready message that already contains the guest's name.

STEP 2 – Put the folder online  (guests need a web address)
  Easiest: go to https://app.netlify.com/drop and drag this whole folder in. You get a link in seconds.
  Or: GitHub > new repository > upload index.html + guests.html + guests.js > Settings > Pages > Deploy from branch.
  Your invitation address will look like  https://your-site.netlify.app/

STEP 3 – Make guest links
  Open  https://your-site.netlify.app/guests.html   (keep this address to yourself)
  Paste your guests, one per line.  Optional number of seats:   Sokha Chan | 2
  Click "Generate links", then click "Download guests.js" and upload that file to the same folder as
  index.html (re-upload it every time you add guests). Then send each guest their own SHORT link, e.g.
      https://your-site.netlify.app/?c=k7m2x
  by Telegram / WhatsApp / SMS, or copy the message into Messenger / Facebook / Line.

HOW IT WORKS
  Each guest gets a short private code. The name is looked up from guests.js, so the link stays short
  and does not show the name. The guest first sees the envelope with their name, taps it, and the
  invitation opens. A link without a code still works and says "Dear Guest".
  (Old long links like index.html?to=Sokha still work too.)
  Tip: a short custom address (buy a domain, or choose a short Netlify site name) looks even more trustworthy.
