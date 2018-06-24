# reset.asm

`reset.asm` is an assembly source containing all of the routines/instructions to execute upon a machine startup or reset. The purpose is to clear memory, load our background and sprite palettes, load the starting variable values, and initialize the PPU.

## Routines

### RESET

The `RESET` routine contains everything we must do *before* we do anything else. We first disable IRQ (**I**nterrupt **R**e**Q**uest), decimal mode (as the version of the CPU used in the NES did not have a decimal mode, unlike the MOS6502), the APU frame IRQ, [NMIs](https://en.wikipedia.org/wiki/Non-maskable_interrupt), and we initialize the stack.

### vblankwait

`vblankwait`, a subroutine, gets called twice in the reset vector; once before we clear memory, and once after. It only contains two lines of executed code--

`BIT $2002`

`BPL vblankwait`

The `BIT` instruction is used to test the bits at a given memory location. If the result is zero, the Z flag is set. The N flag (negative) is set to bit 7, and the V flag (overflow) is set to bit 6. The `BPL` then checks to see if the N flag is set. If it is, then we continue--but if it is not set, meaning the result of the operation was greater than or equal to 0, we continue to loop.

This routine is done to ensure the PPU is ready for us to start using it. Note that memory location `$2002` is the [PPUSTATUS register](https://wiki.nesdev.com/w/index.php/PPU_registers#PPUSTATUS).

### clrmem

The `clrmem` routine initializes the NES RAM from location `$0000` to location `$07FF`; this is done so that we can clear any garbage data that might still be in there for whatever reason. In order to ensure the program executes the way we want, we clear the memory whenever we startup or reset the machine.

The method for doing this is simple, and uses the absolute addressing mode with the X register.

### Loading Palettes, Sprites, Background, and Attribute

The next set of routines load our color palettes, player sprite, background data, and attribute tables.

#### `LoadPalettes`

The routine `LoadPalettes` is used for loading the NES PPU color palettes with the colors we want to use in the game. The first thing we do is read from the `PPUSTATUS` register, location `$2002` in memory. Doing so resets the latch to read from locations `$2005` and `$2006`. Because the NES Data Bus is only 8 bits wide, we can only move one byte of information at a time; however, both location `$2005` -- the `PPUSCROLL` register -- and `$2006` -- `PPUADDR` register -- require two bytes of information. `PPUSCROLL` requires an X coordinate and a Y coordinate, and `PPUADDR` requires a low byte and a high byte for the address (because the 6502 uses 16-bit addresses). Additionally, the CPU and PPU in the NES use separate data buses, and because of this, neither one has direct access to the other's memory. As a result of these discrepancies, we can perform two reads/writes in a row on each of these addresses, which will load/save the 2 bytes that we want. To ensure this is done correctly, we must reset the latch at `$2002` so that we are addressing the correct byte in memory. Failure to reset this latch will result in all sorts of problems.

After reading `$2002` and resetting the latch, we can now write to `$2006`. We use `PPUADDR` to store the address of the data we are going to write into PPU memory. We write the actual data using address `$2007`, `PPUDATA`.

`LoadPalettesLoop` does the actual writing of the palette data into PPU memory. We use our X register as an index; the loop is similar to how a `for` loop operates in a higher-level language. We initialize our _index_, in this case the X register, to 0, perform some operation, and increment the index. If the index reaches a cerain value, we break from the loop. In this case, each time the loop runs, we copy some piece of data to address `$2007` (`PPUDATA`) -- the PPU then takes this data and writes it to the address stored in our PPUADDR register. Every time data is written to PPUDATA, the value in PPUADDR is incremented. The data we are writing is the value add address `palette` + the value in our X register.

`palette` is defined in `galaxypatrol.asm` in Bank 3, beginning at address `$E000`. This section of data contains the values for our color palette.

Once X reaches `#$20` (32), we continue.


#### `LoadSprites`

First, we initialize our index, X, to 0. Next, we store our sprite data in the area of CPU memory designated for it (beginning at `$0200`). We load the value located at address `sprite + X` into location `$0200 + X`. Like `palette`, `sprites` is located in Bank 3 and contains the data for our sprites.

Once X reaches `#$10` (16), we continue.

#### `LoadBackground`

This routine is similar to `LoadPalettes`, except that we begin writing to a different area of PPU memory -- instead of loading `#$3F00` into PPUADDR, we load it with the value `#$2000` -- this is because palette data begins at PPU memory location `$3F00`, but background data begins at PPU memory location `$2000`.

#### `LoadAttribute`

Finally, we run the routine 
