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