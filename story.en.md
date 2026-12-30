# Left on the Bus

// This one file is the whole story.
// A line that starts with // is a note to yourself. It never appears on screen.
// First time? Change only the parts marked [1], [2] and [3].

lang: en
by: Your name here
about: Someone got off the bus and left a phone on the next seat.
start: 2026-05-08 18:20
battery: 42%

## lock
picture: images/bus.svg
// [1] The code and its hint. If you change the numbers, change the hint too.
code: 0508
hint: today, month and day

## home
picture: images/bus.svg

// ----- What was already on the phone -----

## messages
// To give only Messages other colors, delete the // at the start of the next line.
// theme: themes/messages.json

// [2] An old chat. me: is the owner of the phone.
### June
[Thursday, May 7 22:10]
June: what time is your bus tomorrow
me: six
June: i'll pick up the flowers. which shop?
me: i'll tell you tomorrow

## notes

### Mom's birthday
date: May 7
- [x] order the cake
- [x] order flowers. Primrose Corner, closes at seven
- [ ] tell June which shop

// ----- What happens -----

// [3] Messages that arrive when the story starts. Lines that start with > are the answers a player can pick.
## when start
June: why aren't you picking up
June: you said you'd tell me which flower shop
> i found this phone on the bus
> (Hand it to the driver and get off)
  ending Lost and Found
June: oh! you found it?
June: sorry to ask, but could you check the notes? i need the name of the shop
> there's nothing in the notes
  June: ok.. thanks for looking
  ending Empty Hands

// Only a player who opened the note sees this answer.
if open Mom's birthday
  > Primrose Corner. it closes at seven
    June: oh thank you
    June: i can make it if i run
    ending Before Seven

// ----- Endings -----

## ending Before Seven
hint: Read the note, then tell June.
picture: images/flower.svg
You gave the phone back at the next stop.
June pulled one flower out of the bunch and handed it to you.

## ending Empty Hands
hint: Answer without looking.
Primrose Corner turned off its lights at seven.
One bunch of flowers was still on the counter.

## ending Lost and Found
hint: Decide it is not your problem.
The phone went into a drawer at the last stop.
It kept ringing in there for a long time.
