# TI-84 Plus CE Chemistry Solver (TI-BASIC) - CHEM 101 Exams 1-4

Run `CHEM` on the calculator for the menu. It calls one solver per problem type.

| Program | Solves |
|---|---|
| UNITS | SI-prefix / unit conversion (powers of 10, optional unit exponent) |
| DENS | density, water displacement, mass, volume |
| MOLES | grams/moles/atoms, identify an element, same number of atoms |
| ISOTOPE | average mass, missing isotope, % abundance, atoms of an isotope |
| RATIO | masses to formula ratio, mass ratio from a formula |
| LIGHT | wavelength, frequency, photon energy, kJ/mol |
| BOHR | energy change n(i) to n(f), released/absorbed, wavelength |
| ATOMS | protons/neutrons/electrons, element, mass number, charge |
| ENERGY | cost and kWh to kJ |
| MASSC | conservation of mass |
| CONFIG | electron configuration (full + noble gas), valence/core/unpaired electrons, orbital diagram, ion charge, find element from configuration |
| COUNT | subshells, orbitals and electrons per shell or subshell |
| ORDER | sorts subshells by energy |
| TREND | ranks atomic/ionic size, first ionization energy, Zeff |
| IEJUMP | successive ionization energies to valence electrons and element |
| FORM | molar mass from a formula; moles, molecules, atoms of a compound |
| MOLAR | molarity: M from grams, grams from M, volume from M, ion molarity |
| MOLAL | molality: moles, solute grams, solvent grams |
| DILUTE | M1 V1 = M2 V2: solve any one of the four |
| SOLNPCT | mass percent: percent, solute g, solution g |
| STOICH | mole ratio: given grams/moles/particles/mmol to moles, particles, atoms, wanted molar mass grams |
| LIMIT | limiting reagent, excess moles and grams, product grams |
| YIELD | percent yield: percent, actual, theoretical |
| CALOR | q = m c dT: solve q, m, c or dT; calorimeter constant; metal in water |
| DELTAU | delta U = q + w with heat/work signs (IN/OUT, ON/BY), system gains or loses |
| ENUNIT | energy units: J, kJ, cal, kcal |
| VSEPR | electron and molecular shape from bonded groups and lone pairs, bond angle, polarity |
| WAIT | helper: result screen (ENTER=BACK, CLEAR=MAIN MENU) |
| PTAB, ELEM, GETM, SPEC, CFG | helpers: periodic table + first ionization energies (86 elements, symbols uppercase), symbol lookup, species parser (`CA2+`), configuration engine |

## Navigation

```
CHEM  "I NEED" (answer first), then "I HAVE" (your data)
+- AMOUNT MOL G #      GRAMS, MILLIGRAMS, MOLES, MMOL, FORMULA UNITS, ATOMS OR IONS (IONS; shows mol, mmol, g, particles)
+- MOLAR MASS / %      MOLAR MASS (IONS K=7), % OF EACH ELEM, G OF ELEMENT (PCT), MASSES TO FORMULA, ATOMS IN COMPOUND
+- MASS VOL DENSITY    DENSITY: M AND V / DISPLACE, MASS: D AND V, VOLUME: M AND D (DENS), MASS CONSERV, SAME ATOMS
+- ATOM / ELEMENT      P N E COUNTS, SYMBOL+MASS NO, ID: GRAMS+ATOMS, ISOTOPES, TRENDS, IE JUMP
+- LIGHT ENERGY UNITS  LIGHT: WAVELENGTH / FREQUENCY / KJ/MOL, BOHR N TO N, KWH FROM COST, UNIT CONVERT
+- ELECTRONS BONDS     CONFIG, SUBSHELL COUNT, ENERGY ORDER, VALENCE E-, BOND TOOLS, DISSOLVE
+- EXAM 4 TOOLS         7: SOLUTIONS, STOICH YIELD, HEAT SHAPE, QUIT (Q)
   +- SOLUTIONS          8: MOLARITY, MOLALITY, DILUTION, MASS % SOLN
   +- STOICH YIELD       9: STOICHIOMETRY, LIMITING REAGENT, PERCENT YIELD
   +- HEAT SHAPE         A: HEAT Q M C DT, DELTA U, ENERGY UNITS, VSEPR SHAPE
   +- QUIT               Q: ends the program
```

Exam 4 menu labels: `7` is the EXAM 4 TOOLS entry in the main menu. Its submenus are `8` (8A MOLARITY, 8B MOLALITY, 8C DILUTION, 8D MASS % SOLN), `9` (9A STOICHIOMETRY, 9B LIMITING REAGENT, 9C PERCENT YIELD) and `A` (A1 CALOR, A2 DELTAU, A3 ENUNIT, A4 VSEPR). Each item sets `K` and calls its solver, then jumps to its return label `R8`, `R9` or `RA` (prgmWAIT, then back to that submenu; CLEAR goes to the main menu). BACK in `8`, `9` or `A` goes to `7`. QUIT is in `7`, not the main menu. All labels are 1-2 characters and unique.

Preset mode: CHEM sets `K` before every solver call (0 = the solver shows its own menu, as before). DENS, IONS, PCT, LIGHT, ATOMS and MOLES use `If U or K:Goto S` to skip their menu when K is nonzero, and their first prompt accepts 0 (or "0") as BACK. IONS K=7 is molar mass only.
Exam 4 solvers with a menu (`If U or K:Goto S`) skip it the same way; LIMIT has no menu (it just prompts), and VSEPR checks only `U`, so its menu always shows. Divide-by-zero inputs print `DIV BY 0` and return to the category menu.
Example, "mmol of Ca(NO3)2 in 4.78E22 formula units": AMOUNT, FORMULA UNITS, formula `Ca(NO3)2`, ion 0, amount 4.78E22, 0.

Back convention (TI-BASIC has no comments, so it is documented here):
- Every Menu ends with BACK (the main menu has no BACK; QUIT is inside EXAM 4 TOOLS). In a solver, BACK is `"BACK",0` pointing at `Lbl 0 : ~1->U : Return` placed just before `Lbl S`.
- A solver without a menu accepts 0 at its first prompt (`"VALUE (0=BACK):"`); the prompt text says so. Text prompts use the string "0" (CONFIG gas prompt uses "Q" because 0 means none; IEJUMP uses `{0}`). Both do `~1->U : Return`.
- After every solver CHEM runs `prgmWAIT`: it shows "ENTER=BACK, CLEAR=MAIN MENU" and waits with getKey. ENTER returns to the category menu (so the next tool is one pick away), CLEAR to the main menu. If the solver set `U=~1` (BACK), WAIT resets `U` to 0 and skips the wait, returning straight to the category menu.
- Test mode is unchanged: `U=1` skips menus and prompts (and the BACK checks, which sit inside `If not(U)`).

### Adding a solver (new `src/NAME.txt` + one menu entry)
Solver boilerplate:
```
:If not(U):ClrHome
:If U or K:Goto S
:Menu("TITLE","OPTION A",1,"OPTION B",2,"BACK",0)
:Lbl 1
:1->K
:Goto S
:Lbl 2
:2->K
:Goto S
:Lbl 0
:~1->U
:Return
:Lbl S
:If not(U):Then
:Input "FIRST (0=BACK):",A
:If not(A):Then
:~1->U
:Return
:End
...other Input lines...
:End
(compute and Disp, never Pause; WAIT does it)
```
No-menu solvers omit the Menu/Lbl block and keep the 0 check on the first Input. Never `Stop` or `Pause` at the end, and never use `U` for anything but test mode/back.
Menu entry in `src/CHEM.txt`, 2 edits: add `,"NAME",E1` before `"BACK"` in the category Menu line (max 7 items per Menu), and add one line `:Lbl E1:prgmNAME:Goto R6` below it (use `R<category number>` of the category you edited). The main menu is full at 7 items, so a new category must replace or merge an existing entry, or go under EXAM 4 TOOLS (item 7). Labels must be unique, 1-2 characters.

Constants: h = 6.63E-34, c = 3E8, N_A = 6.022E23, Rydberg energy 2.18E-18 J (from the exam's answer key).

## Layout
- `INSTALL_PROMPT.md` paste into any LLM for step-by-step help installing the programs on your calculator and fixing install problems
- `TEACHER_PROMPT.md` paste into any LLM to turn it into a tutor for this program
- `src/*.txt` programs, `tests/*.txt` test programs, `tokens/8X.xml` official token table
- `build.ps1` compiles both into `build/send/*.8xp` (programs to put on the calculator) and `build/tests/*.8xp` (test programs, CEmu only); write source as the calculator editor shows it (`Disp "HI"`, `~` for the negative sign, `|E` for scientific notation, `->` for store). The build prints any multi-letter tokens it matched so accidental ones are visible.
- `test.ps1 TNAME...` boots CEmu with the ROM, sends all programs, runs each test, saves `docs/TNAME.png`
- `New folder/thing.rom` ROM dumped from the calculator (gitignored, never commit)

## Testing
CEmu can send files, launch, and screenshot, but cannot press keys. Solvers skip their prompts when `U=1`, so each test sets `U` and the inputs, then calls the solver. Menus and `Input` prompts are not exercised by tests.

## Input convention for formula/species Strs (BONDS, DISS, PCT, IONS, VALE, CONFIG, FORM)
ALL CAPS works: `CA(NO3)2`, `NACL`, `MGSO4`, `NH4NO3`, `H2O`, `HF`, `CO2`, `CO(NO3)2`. Mixed case also works in the formula parsers (FPAR: IONS, PCT), and is how you force a reading: `Co` is always cobalt, `CO` follows the rule below. Species lists (CONFIG, TREND, VALE, BONDS) take space-separated uppercase symbols (`FE3+ CL-`).
FPAR first normalizes the string left to right: two adjacent capitals that spell an element become one symbol (`CA`, `NA`, `CL`, `PB`, `SI`), otherwise each capital is its own one-letter element. Left to right matters (`CAS` = Ca+S, `PBI2` = Pb+I2, `NACL` = Na+Cl). Exceptions, chemically most likely for first-year chem:
- `HF`, `HO`, `PO` are always two elements (hydrogen fluoride, `H3PO4`), never hafnium/holmium/polonium.
- `CO`, `CS`, `SC` are the metals (cobalt, cesium, scandium) only at the very start of the formula, and `CO`/`CS` only when not followed by a digit or the end. So `CO(NO3)2`, `COCL2`, `CSCL` are cobalt/cesium; `CO2`, `CS2`, `CO`, `CH3COOH`, `NA2CO3`, `KSCN` are carbon + oxygen/sulfur. Use mixed case (`Co2(SO4)3`, `Hf`) for anything else.
- Every other valid two-capital pair is the element (`NI` nickel, `SN` tin, `BE`, `BI`, `NB`, `OS`).
DISS parses its first element with the same CO/CS rule and prints charges with a space ("CO 2+" = cobalt ion, "SO4 2-").

BONDS rules (checked against the Exam 3 practice key Q13/Q17/Q19/Q28/Q35/Q36 and review Q18-Q20): smaller atom = more electronegative = shorter and stronger single bond; higher bond order = shorter and stronger.
