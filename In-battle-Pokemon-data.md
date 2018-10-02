Nested pointers to 192 bytes of data per Pokemon, for the two Pokemon currently out in a PBR Singles battle.  May be useful for new features.

Most data is modifiable.  Modifying data may fail to trigger appropriate animations.  Note memory reads sometimes fail about 1/1000 of the time, reading 0 instead of whatever the correct value is.  This seems to happen only with 92xxxxxx addresses, and not with the 80xxxxxx addresses.

NestedLoc is defined in pbrEngine/memorymap/addresses.py.

IB_BLUE             = NestedLoc(0x6405C0, 192, [0x30, 0x2D40])
IB_RED              = NestedLoc(0x6405C0, 192, [0x30, 0x2D40 + 0x192])

These contain garbage prior to the appearance of the first move selection screen of the battle.

Below are incomplete notes on the data present:
0x00 	species
0x02	atk
0x04	def
0x06 	spe
0x08 	spA
0x0A 	spD
0x0C 	move 1	
0x0E 	move 2
0x10 	move 3
0x12 	move 4

0x19 	atk stage
0x1A 	def stage
0x1B 	spe stage
0x1C 	spA stage
0x1D 	spD stage
0x1E 	acc stage
0x1F 	eva stage

0x24	type 1
0x25 	type 2

0x27	ability

0x2C	PP move 1
0x2D	PP move 2
0x2E	PP move 3
0x2F	PP move 4

0x34	Level (never updates visually and resets on switch)
0x35	Happiness


0x3E 	Curr HP

0x42	Max HP 

0x6E	toxic psn countup
0x6F	status flags

0x70	0x10 = curse, 0x80 = torment
0x71	love (0x1 with blue mon, 0x2 with red mon)
		0x40 = recharge
0x72	outrage, bide
0x73 	0x8 = flinch, 0x7 = confusion coundown

0x78	Item
0x7F	Ball



# If Curr HP is over max HP, getting damaged will reduce health to max hp.  so to increase hp you should update both curr and max hps to have it work properly.
# curr hp updates show up on overlay, but max hp updates don't.
# status flags:
	0x80 = toxic psn
	0x40 = prz
	0x20 = frz
	0x10 = brn
	0x08 = psn
	0x07 = sleep countdown
	
TYPES
    NORMAL      = 0X00
    FIGHTING    = 0X01
    FLYING      = 0X02
    POISON      = 0X03
    GROUND      = 0X04
    ROCK        = 0X05
    BUG         = 0X06
    GHOST       = 0X07
    STEEL       = 0X08

    FIRE        = 0X0A
    WATER       = 0X0B
    GRASS       = 0X0C
    ELECTRIC    = 0X0D
    PSYCHIC     = 0X0E
    ICE         = 0X0F
    DRAGON      = 0X10
    DARK        = 0X11
    # Manually setting 0X09, 0X12 results in typeless behavior. Probably the same
    # for 0x13+.
	
It's possible there may be some errors in these notes.