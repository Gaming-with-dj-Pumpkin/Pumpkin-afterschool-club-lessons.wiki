# Computer program

A computer program is a [sequence](https://en.wikipedia.org/wiki/Sequence) or set of instructions in a [programming language](https://en.wikipedia.org/wiki/Programming_language) for a [computer](https://en.wikipedia.org/wiki/Computer) to [execute](https://en.wikipedia.org/wiki/Execution_(computing)). It is one component of [software](https://en.wikipedia.org/wiki/Software), which also includes [documentation](https://en.wikipedia.org/wiki/Software_documentation) and other intangible components.[[1]](https://en.wikipedia.org/wiki/Computer_program#cite_note-ISO_2020-1)

A computer program in its human-readable form is called [source code](https://en.wikipedia.org/wiki/Source_code). Source code needs another computer program to [execute](https://en.wikipedia.org/wiki/Execution_(computing)) because computers can only execute their native [machine instructions](https://en.wikipedia.org/wiki/Machine_code). Therefore, source code may be translated to machine instructions using the language's [compiler](https://en.wikipedia.org/wiki/Compiler). ([Assembly language](https://en.wikipedia.org/wiki/Assembly_language) programs are translated using an [assembler](https://en.wikipedia.org/wiki/Assembler_(computing)).) The resulting file is called an [executable](https://en.wikipedia.org/wiki/Executable). Alternatively, source code may execute within the language's [interpreter](https://en.wikipedia.org/wiki/Interpreter_(computing)).[[2]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch1-7-2)

If the executable is requested for execution, then the [operating system](https://en.wikipedia.org/wiki/Operating_system) [loads](https://en.wikipedia.org/wiki/Loader_(computing)) it into [memory](https://en.wikipedia.org/wiki/Random-access_memory) and starts a [process](https://en.wikipedia.org/wiki/Process_(computing)).[[3]](https://en.wikipedia.org/wiki/Computer_program#cite_note-osc-ch4-p98-3) The [central processing unit](https://en.wikipedia.org/wiki/Central_processing_unit) will soon [switch](https://en.wikipedia.org/wiki/Context_switch) to this process so it can [fetch, decode, and then execute](https://en.wikipedia.org/wiki/Instruction_cycle) each machine instruction.[[4]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch2-p32-4)

If the source code is requested for execution, then the operating system loads the corresponding interpreter into memory and starts a process. The interpreter then loads the source code into memory to translate and execute each [statement](https://en.wikipedia.org/wiki/Statement_(computer_science)).[[2]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch1-7-2) Running the source code is slower than running an executable.[[a]](https://en.wikipedia.org/wiki/Computer_program#cite_note-5) Moreover, the interpreter must be installed on the computer.

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/7553065e-4805-4879-86b5-793d614bddc1)


Example computer program

The ["Hello, World!" program](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) is used to illustrate a language's basic [syntax](https://en.wikipedia.org/wiki/Syntax_(programming_languages)). The syntax of the language [BASIC](https://en.wikipedia.org/wiki/Dartmouth_BASIC) (1964) was intentionally limited to make the language easy to learn.[[5]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-30_quote1-6) For example, [variables](https://en.wikipedia.org/wiki/Variable_(computer_science)) are not [declared](https://en.wikipedia.org/wiki/Declaration_(computer_programming)) before being used.[[6]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-31-7) Also, variables are automatically initialized to zero.[[6]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-31-7) Here is an example computer program, in Basic, to [average](https://en.wikipedia.org/wiki/Average) a list of numbers:[[7]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-30-8)

10 INPUT "How many numbers to average?", A
20 FOR I = 1 TO A
30 INPUT "Enter number:", B
40 LET C = C + B
50 NEXT I
60 LET D = C/A
70 PRINT "The average is", D
80 END

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/bbb849ae-72f6-4e05-bebd-f5c3b116d833)


Once the mechanics of basic computer programming are learned, more sophisticated and powerful languages are available to build large computer systems.[[8]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-30_quote2-9)

# History

See also: [Computer programming § History](https://en.wikipedia.org/wiki/Computer_programming#History), [Programmer § History](https://en.wikipedia.org/wiki/Programmer#History), [History of computing](https://en.wikipedia.org/wiki/History_of_computing), [History of programming languages](https://en.wikipedia.org/wiki/History_of_programming_languages), and [History of software](https://en.wikipedia.org/wiki/History_of_software)
Improvements in [software development](https://en.wikipedia.org/wiki/Software_development) are the result of improvements in [computer hardware](https://en.wikipedia.org/wiki/Computer_hardware). At each stage in hardware's history, the task of [computer programming](https://en.wikipedia.org/wiki/Computer_programming) changed dramatically.

## Analytical Engine

In 1837, [Jacquard's loom](https://en.wikipedia.org/wiki/Jacquard_machine) inspired [Charles Babbage](https://en.wikipedia.org/wiki/Charles_Babbage) to attempt to build the [Analytical Engine](https://en.wikipedia.org/wiki/Analytical_Engine).[[9]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch1-p16-10) The names of the components of the calculating device were borrowed from the textile industry. In the textile industry, yarn was brought from the store to be milled. The device had a "store" which consisted of memory to hold 1,000 numbers of 50 decimal digits each.[[10]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch1-p14-11) Numbers from the "store" were transferred to the "mill" for processing. It was programmed using two sets of perforated cards. One set directed the operation and the other set inputted the variables.[[9]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch1-p16-10)[[11]](https://en.wikipedia.org/wiki/Computer_program#cite_note-12) However, the thousands of cogged wheels and gears never fully worked together, even after Babbage spent more than £17,000 of government money.[[12]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch1-p15-13)

[Ada Lovelace](https://en.wikipedia.org/wiki/Ada_Lovelace) worked for Charles Babbage to create a description of the Analytical Engine (1843).[[13]](https://en.wikipedia.org/wiki/Computer_program#cite_note-14) The description contained Note G which completely detailed a method for calculating [Bernoulli numbers](https://en.wikipedia.org/wiki/Bernoulli_number) using the Analytical Engine. This note is recognized by some historians as the world's first computer program.[[12]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch1-p15-13) Other historians consider Babbage himself wrote the first computer program for the Analytical Engine. It listed a sequence of operations to compute the solution for a system of two linear equations.[[14]](https://en.wikipedia.org/wiki/Computer_program#cite_note-15)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/0d7e0f2a-27cd-4ee9-b4e7-5d8ad848ddfe)


## Universal Turing machine

In 1936, [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) introduced the [Universal Turing machine](https://en.wikipedia.org/wiki/Universal_Turing_machine), a theoretical device that can model every computation.[[15]](https://en.wikipedia.org/wiki/Computer_program#cite_note-discrete-ch10-p654-16) It is a [finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine) that has an infinitely long read/write tape. The machine can move the tape back and forth, changing its contents as it performs an [algorithm](https://en.wikipedia.org/wiki/Algorithm). The machine starts in the initial state, goes through a sequence of steps, and halts when it encounters the halt state.[[16]](https://en.wikipedia.org/wiki/Computer_program#cite_note-formal_languages-ch9-p234-17) All present-day computers are [Turing complete](https://en.wikipedia.org/wiki/Turing_completeness).[[17]](https://en.wikipedia.org/wiki/Computer_program#cite_note-formal_languages-ch9-p243-18)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/02a4463d-7e24-4109-8092-ee0e19d66f72)


## ENIAC

The [Electronic Numerical Integrator And Computer](https://en.wikipedia.org/wiki/ENIAC) (ENIAC) was built between July 1943 and Fall 1945. It was a [Turing complete](https://en.wikipedia.org/wiki/Turing_complete), general-purpose computer that used 17,468 [vacuum tubes](https://en.wikipedia.org/wiki/Vacuum_tube) to create the [circuits](https://en.wikipedia.org/wiki/Electronic_circuit). At its core, it was a series of [Pascalines](https://en.wikipedia.org/wiki/Pascaline) wired together.[[18]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch5-p102-19) Its 40 units weighed 30 tons, occupied 1,800 square feet (167 m2), and consumed $650 per hour ([in 1940s currency](https://en.wikipedia.org/wiki/Inflation)) in electricity when idle.[[18]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch5-p102-19) It had 20 [base-10](https://en.wikipedia.org/wiki/Base-10) [accumulators](https://en.wikipedia.org/wiki/Accumulator_(computing)). Programming the ENIAC took up to two months.[[18]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch5-p102-19) Three function tables were on wheels and needed to be rolled to fixed function panels. Function tables were connected to function panels by plugging heavy black cables into [plugboards](https://en.wikipedia.org/wiki/Plugboard). Each function table had 728 rotating knobs. Programming the ENIAC also involved setting some of the 3,000 switches. Debugging a program took a week.[[19]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch5-p94-20) It ran from 1947 until 1955 at [Aberdeen Proving Ground](https://en.wikipedia.org/wiki/Aberdeen_Proving_Ground), calculating hydrogen bomb parameters, predicting weather patterns, and producing firing tables to aim artillery guns.[[20]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch5-p107-21)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/1f88e70c-c93a-4bba-b49f-8cd160691f95)


## Stored-program computers

Instead of plugging in cords and turning switches, a [stored-program computer](https://en.wikipedia.org/wiki/Stored-program_computer) loads its instructions into [memory](https://en.wikipedia.org/wiki/Random-access_memory) just like it loads its data into memory.[[21]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch6-p120-22) As a result, the computer could be programmed quickly and perform calculations at very fast speeds.[[22]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch6-p118-23) [Presper Eckert](https://en.wikipedia.org/wiki/J._Presper_Eckert) and [John Mauchly](https://en.wikipedia.org/wiki/John_Mauchly) built the ENIAC. The two engineers introduced the stored-program concept in a three-page memo dated February 1944.[[23]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch6-p119-24) Later, in September 1944, [Dr. John von Neumann](https://en.wikipedia.org/wiki/John_von_Neumann) began working on the ENIAC project. On June 30, 1945, von Neumann published the [First Draft of a Report on the EDVAC](https://en.wikipedia.org/wiki/First_Draft_of_a_Report_on_the_EDVAC), which equated the structures of the computer with the structures of the human brain.[[22]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch6-p118-23) The design became known as the [von Neumann architecture](https://en.wikipedia.org/wiki/Von_Neumann_architecture). The architecture was simultaneously deployed in the constructions of the [EDVAC](https://en.wikipedia.org/wiki/EDVAC) and [EDSAC](https://en.wikipedia.org/wiki/EDSAC) computers in 1949.[[24]](https://en.wikipedia.org/wiki/Computer_program#cite_note-eniac-ch6-p123-25)

The [IBM System/360](https://en.wikipedia.org/wiki/IBM_System/360) (1964) was a family of computers, each having the same [instruction set architecture](https://en.wikipedia.org/wiki/Instruction_set). The [Model 20](https://en.wikipedia.org/wiki/IBM_System/360_Model_20) was the smallest and least expensive. Customers could upgrade and retain the same [application software](https://en.wikipedia.org/wiki/Application_software).[[25]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch1-p21-26) The [Model 195](https://en.wikipedia.org/wiki/IBM_System/360_Model_195) was the most premium. Each System/360 model featured [multiprogramming](https://en.wikipedia.org/wiki/Computer_multitasking#Multiprogramming)[[25]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch1-p21-26)—having multiple [processes](https://en.wikipedia.org/wiki/Process_(computing)) in [memory](https://en.wikipedia.org/wiki/Random-access_memory) at once. When one process was waiting for [input/output](https://en.wikipedia.org/wiki/Input/output), another could compute.

IBM planned for each model to be programmed using [PL/1](https://en.wikipedia.org/wiki/PL/1).[[26]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-27-27) A committee was formed that included [COBOL](https://en.wikipedia.org/wiki/COBOL), [Fortran](https://en.wikipedia.org/wiki/Fortran) and [ALGOL](https://en.wikipedia.org/wiki/ALGOL) programmers. The purpose was to develop a language that was comprehensive, easy to use, extendible, and would replace Cobol and Fortran.[[26]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-27-27) The result was a large and complex language that took a long time to [compile](https://en.wikipedia.org/wiki/Compiler).[[27]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-29-28)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/ba98ce55-1d3c-471c-9a91-4cee11e4408c)


Computers manufactured until the 1970s had front-panel switches for manual programming.[[28]](https://en.wikipedia.org/wiki/Computer_program#cite_note-osc-ch1-p6-29) The computer program was written on paper for reference. An instruction was represented by a configuration of on/off settings. After setting the configuration, an execute button was pressed. This process was then repeated. Computer programs also were automatically inputted via [paper tape](https://en.wikipedia.org/wiki/Paper_tape), [punched cards](https://en.wikipedia.org/wiki/Punched_cards) or [magnetic-tape](https://en.wikipedia.org/wiki/9-track_tape). After the medium was loaded, the starting address was set via switches, and the execute button was pressed.[[28]](https://en.wikipedia.org/wiki/Computer_program#cite_note-osc-ch1-p6-29)

## Very Large Scale Integration

A major milestone in software development was the invention of the [Very Large Scale Integration](https://en.wikipedia.org/wiki/Very_Large_Scale_Integration) (VLSI) circuit (1964).[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) Following [World War II](https://en.wikipedia.org/wiki/World_War_II), tube-based technology was replaced with [point-contact transistors](https://en.wikipedia.org/wiki/Point-contact_transistor) (1947) and [bipolar junction transistors](https://en.wikipedia.org/wiki/Bipolar_junction_transistor) (late 1950s) mounted on a [circuit board](https://en.wikipedia.org/wiki/Circuit_board).[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) [During the 1960s](https://en.wikipedia.org/wiki/Invention_of_the_integrated_circuit), the [aerospace](https://en.wikipedia.org/wiki/Aerospace) industry replaced the circuit board with an [integrated circuit chip](https://en.wikipedia.org/wiki/Integrated_circuit).[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30)

[Robert Noyce](https://en.wikipedia.org/wiki/Robert_Noyce), co-founder of [Fairchild Semiconductor](https://en.wikipedia.org/wiki/Fairchild_Semiconductor) (1957) and [Intel](https://en.wikipedia.org/wiki/Intel) (1968), achieved a technological improvement to refine the [production](https://en.wikipedia.org/wiki/Semiconductor_device_fabrication) of [field-effect transistors](https://en.wikipedia.org/wiki/Field-effect_transistor) (1963).[[30]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digital_age-31) The goal is to alter the [electrical resistivity and conductivity](https://en.wikipedia.org/wiki/Electrical_resistivity_and_conductivity) of a [semiconductor junction](https://en.wikipedia.org/wiki/P%E2%80%93n_junction). First, naturally occurring [silicate minerals](https://en.wikipedia.org/wiki/Silicate_minerals) are converted into [polysilicon](https://en.wikipedia.org/wiki/Polycrystalline_silicon) rods using the [Siemens process](https://en.wikipedia.org/wiki/Siemens_process).[[31]](https://en.wikipedia.org/wiki/Computer_program#cite_note-osti-32) The [Czochralski process](https://en.wikipedia.org/wiki/Czochralski_method) then converts the rods into a [monocrystalline silicon](https://en.wikipedia.org/wiki/Monocrystalline_silicon), [boule crystal](https://en.wikipedia.org/wiki/Boule_(crystal)).[[32]](https://en.wikipedia.org/wiki/Computer_program#cite_note-britannica_wafer-33) The [crystal](https://en.wikipedia.org/wiki/Crystal) is then thinly sliced to form a [wafer](https://en.wikipedia.org/wiki/Wafer_(electronics)) [substrate](https://en.wikipedia.org/wiki/Substrate_(materials_science)). The [planar process](https://en.wikipedia.org/wiki/Planar_process) of [photolithography](https://en.wikipedia.org/wiki/Photolithography) then integrates unipolar transistors, [capacitors](https://en.wikipedia.org/wiki/Capacitor), [diodes](https://en.wikipedia.org/wiki/Diode), and [resistors](https://en.wikipedia.org/wiki/Resistor) onto the wafer to build a matrix of [metal–oxide–semiconductor](https://en.wikipedia.org/wiki/Metal%E2%80%93oxide%E2%80%93semiconductor) (MOS) transistors.[[33]](https://en.wikipedia.org/wiki/Computer_program#cite_note-anysilicon-34)[[34]](https://en.wikipedia.org/wiki/Computer_program#cite_note-britannica_micropressor-35) The MOS transistor is the primary component in integrated circuit chips.[[30]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digital_age-31)

Originally, integrated circuit chips had their function set during manufacturing. During the 1960s, controlling the electrical flow migrated to programming a [matrix](https://en.wikipedia.org/wiki/Diode_matrix) of [read-only memory](https://en.wikipedia.org/wiki/Read-only_memory) (ROM). The matrix resembled a two-dimensional array of fuses.[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) The process to embed instructions onto the matrix was to burn out the unneeded connections.[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) There were so many connections, [firmware](https://en.wikipedia.org/wiki/Firmware) programmers wrote a computer program on another chip to oversee the burning.[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) The technology became known as [Programmable ROM](https://en.wikipedia.org/wiki/Programmable_ROM). In 1971, Intel [installed the computer program onto the chip](https://en.wikipedia.org/wiki/Stored-program_computer) and named it the [Intel 4004](https://en.wikipedia.org/wiki/Intel_4004) [microprocessor](https://en.wikipedia.org/wiki/Microprocessor).[[35]](https://en.wikipedia.org/wiki/Computer_program#cite_note-intel_4004-36)


![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/99de4ae8-a3e9-49d5-8676-e0eb205eaf6e)


The terms microprocessor and [central processing unit](https://en.wikipedia.org/wiki/Central_processing_unit) (CPU) are now used interchangeably. However, CPUs predate microprocessors. For example, the [IBM System/360](https://en.wikipedia.org/wiki/IBM_System/360) (1964) had a CPU made from [circuit boards containing discrete components on ceramic substrates](https://en.wikipedia.org/wiki/IBM_Solid_Logic_Technology).[[36]](https://en.wikipedia.org/wiki/Computer_program#cite_note-ibm_360-37)

## Sac State 8008
The Intel 4004 (1971) was a 4-[bit](https://en.wikipedia.org/wiki/Bit) microprocessor designed to run the [Busicom](https://en.wikipedia.org/wiki/Busicom) calculator. Five months after its release, Intel released the [Intel 8008](https://en.wikipedia.org/wiki/Intel_8008), an 8-bit microprocessor. Bill Pentz led a team at [Sacramento State](https://en.wikipedia.org/wiki/California_State_University,_Sacramento) to build the first [microcomputer](https://en.wikipedia.org/wiki/Microcomputer) using the Intel 8008: the Sac State 8008 (1972).[[37]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cnet-38) Its purpose was to store patient medical records. The computer supported a [disk operating system](https://en.wikipedia.org/wiki/Disk_operating_system) to run a [Memorex](https://en.wikipedia.org/wiki/Memorex), 3-[megabyte](https://en.wikipedia.org/wiki/Megabyte), [hard disk drive](https://en.wikipedia.org/wiki/Hard_disk_drive).[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) It had a color display and keyboard that was packaged in a single console. The disk operating system was programmed using [IBM's Basic Assembly Language (BAL)](https://en.wikipedia.org/wiki/IBM_Basic_Assembly_Language_and_successors). The medical records application was programmed using a [BASIC](https://en.wikipedia.org/wiki/BASIC) interpreter.[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30) However, the computer was an evolutionary dead-end because it was extremely expensive. Also, it was built at a public university lab for a specific purpose.[[37]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cnet-38) Nonetheless, the project contributed to the development of the [Intel 8080](https://en.wikipedia.org/wiki/Intel_8080) (1974) [instruction set](https://en.wikipedia.org/wiki/Instruction_set_architecture).[[29]](https://en.wikipedia.org/wiki/Computer_program#cite_note-digibarn_bp-30)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/1a07bcf0-1ab9-4ee0-8dc1-16c0102850dd)


## x86 series

In 1978, the modern software development environment began when Intel upgraded the [Intel 8080](https://en.wikipedia.org/wiki/Intel_8080) to the [Intel 8086](https://en.wikipedia.org/wiki/Intel_8086). Intel simplified the Intel 8086 to manufacture the cheaper [Intel 8088](https://en.wikipedia.org/wiki/Intel_8088).[[38]](https://en.wikipedia.org/wiki/Computer_program#cite_note-infoworld_8-23-82-39) [IBM](https://en.wikipedia.org/wiki/IBM) embraced the Intel 8088 when they entered the [personal computer](https://en.wikipedia.org/wiki/Personal_computer) market (1981). As [consumer](https://en.wikipedia.org/wiki/Consumer) [demand](https://en.wikipedia.org/wiki/Demand) for personal computers increased, so did Intel's microprocessor development. The succession of development is known as the [x86 series](https://en.wikipedia.org/wiki/X86). The [x86 assembly language](https://en.wikipedia.org/wiki/X86_assembly_language) is a family of [backward-compatible](https://en.wikipedia.org/wiki/Backward-compatible) [machine instructions](https://en.wikipedia.org/wiki/Machine_instruction). Machine instructions created in earlier microprocessors were retained throughout microprocessor upgrades. This enabled consumers to purchase new computers without having to purchase new [application software](https://en.wikipedia.org/wiki/Application_software). The major categories of instructions are:[[b]](https://en.wikipedia.org/wiki/Computer_program#cite_note-40)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/5e0c127a-08f6-454f-9352-b0d071874f2c)


Memory instructions to set and access numbers and [strings](https://en.wikipedia.org/wiki/String_(computer_science)) in [random-access memory](https://en.wikipedia.org/wiki/Random-access_memory).
Integer [arithmetic logic unit](https://en.wikipedia.org/wiki/Arithmetic_logic_unit) (ALU) instructions to perform the primary arithmetic operations on [integers](https://en.wikipedia.org/wiki/Integers).
Floating point ALU instructions to perform the primary arithmetic operations on [real numbers](https://en.wikipedia.org/wiki/Real_number).
[Call stack](https://en.wikipedia.org/wiki/Call_stack) instructions to push and pop [words](https://en.wikipedia.org/wiki/Word_(computer_architecture)) needed to allocate memory and interface with [functions](https://en.wikipedia.org/wiki/Function_(computer_programming)).
[Single instruction, multiple data](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) (SIMD) instructions[[c]](https://en.wikipedia.org/wiki/Computer_program#cite_note-41) to increase speed when multiple processors are available to perform the same [algorithm](https://en.wikipedia.org/wiki/Algorithm) on an [array of data](https://en.wikipedia.org/wiki/Array_data_structure).

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/dca073c3-8381-4601-93e7-79c5eafdd59a)


## Changing programming environment

VLSI circuits enabled the [programming environment](https://en.wikipedia.org/wiki/Integrated_development_environment) to advance from a [computer terminal](https://en.wikipedia.org/wiki/Computer_terminal) (until the 1990s) to a [graphical user interface](https://en.wikipedia.org/wiki/Graphical_user_interface) (GUI) computer. Computer terminals limited programmers to a single [shell](https://en.wikipedia.org/wiki/Shell_(computing)) running in a [command-line environment](https://en.wikipedia.org/wiki/Command-line_interface). During the 1970s, full-screen source code editing became possible through a [text-based user interface](https://en.wikipedia.org/wiki/Text-based_user_interface). Regardless of the technology available, the goal is to program in a [programming language](https://en.wikipedia.org/wiki/Programming_language)

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/9adb9e0d-7699-435a-ad71-079ca2637934)


# Programming paradigms and languages

[Programming language](https://en.wikipedia.org/wiki/Programming_language) features exist to provide building blocks to be combined to express programming ideals.[[39]](https://en.wikipedia.org/wiki/Computer_program#cite_note-stroustrup-ch1-10-42) Ideally, a programming language should:[[39]](https://en.wikipedia.org/wiki/Computer_program#cite_note-stroustrup-ch1-10-42)

express ideas directly in the code.
express independent ideas independently.
express relationships among ideas directly in the code.
combine ideas freely.
combine ideas only where combinations make sense.
express simple ideas simply.
The programming style of a programming language to provide these building blocks may be categorized into [programming paradigms](https://en.wikipedia.org/wiki/Programming_paradigm).[[40]](https://en.wikipedia.org/wiki/Computer_program#cite_note-stroustrup-ch1-11-43) For example, different paradigms may differentiate:[[40]](https://en.wikipedia.org/wiki/Computer_program#cite_note-stroustrup-ch1-11-43)

[procedural languages](https://en.wikipedia.org/wiki/Procedural_programming), [functional languages](https://en.wikipedia.org/wiki/Functional_programming), and [logical languages](https://en.wikipedia.org/wiki/Logic_programming).
different levels of [data abstraction](https://en.wikipedia.org/wiki/Abstraction_(computer_science)).
different levels of [class hierarchy](https://en.wikipedia.org/wiki/Class_hierarchy).
different levels of input [datatypes](https://en.wikipedia.org/wiki/Data_type), as in [container types](https://en.wikipedia.org/wiki/Container_(abstract_data_type)) and [generic programming](https://en.wikipedia.org/wiki/Generic_programming).
Each of these programming styles has contributed to the synthesis of different programming languages.[[40]](https://en.wikipedia.org/wiki/Computer_program#cite_note-stroustrup-ch1-11-43)

A programming language is a set of [keywords](https://en.wikipedia.org/wiki/Reserved_word), [symbols](https://en.wikipedia.org/wiki/Character_(computing)), [identifiers](https://en.wikipedia.org/wiki/Identifier_(computer_languages)), and rules by which programmers can communicate instructions to the computer.[[41]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p159-44) They follow a set of rules called a [syntax](https://en.wikipedia.org/wiki/Syntax_(programming_languages)).[[41]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p159-44)

Keywords are reserved words to form [declarations](https://en.wikipedia.org/wiki/Declaration_(computer_programming)) and [statements](https://en.wikipedia.org/wiki/Statement_(computer_science)).
Symbols are characters to form [operations](https://en.wikipedia.org/wiki/Operation_(mathematics)), [assignments](https://en.wikipedia.org/wiki/Assignment_(computer_science)), [control flow](https://en.wikipedia.org/wiki/Control_flow), and [delimiters](https://en.wikipedia.org/wiki/Delimiter).
Identifiers are words created by programmers to form [constants](https://en.wikipedia.org/wiki/Constant_(computer_programming)), [variable names](https://en.wikipedia.org/wiki/Variable_(computer_science)), [structure names](https://en.wikipedia.org/wiki/Record_(computer_science)), and [function names](https://en.wikipedia.org/wiki/Function_(computer_programming)).
Syntax Rules are defined in the [Backus–Naur form](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form).
Programming languages get their basis from [formal languages](https://en.wikipedia.org/wiki/Formal_language).[[42]](https://en.wikipedia.org/wiki/Computer_program#cite_note-fla-ch1-p2-45) The purpose of defining a solution in terms of its formal language is to generate an [algorithm](https://en.wikipedia.org/wiki/Algorithm) to solve the underlining problem.[[42]](https://en.wikipedia.org/wiki/Computer_program#cite_note-fla-ch1-p2-45) An algorithm is a sequence of simple instructions that solve a problem.[[43]](https://en.wikipedia.org/wiki/Computer_program#cite_note-dsa-ch2-p29-46)

## Generations of programming language

Main article: Programming language generations
The evolution of programming language began when the EDSAC (1949) used the first stored computer program in its von Neumann architecture.[44] Programming the [EDSAC](https://en.wikipedia.org/wiki/EDSAC) was in the first [generation of programming language](https://en.wikipedia.org/wiki/Programming_language_generations).

The [first generation of programming language](https://en.wikipedia.org/wiki/First-generation_programming_language) is [machine language](https://en.wikipedia.org/wiki/Machine_language).[[45]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160-48) Machine language requires the programmer to enter instructions using instruction numbers called [machine code](https://en.wikipedia.org/wiki/Machine_code). For example, the ADD operation on the [PDP-11](https://en.wikipedia.org/wiki/PDP-11) has instruction number 24576.[[46]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch7-p399-49)
The [second generation of programming language](https://en.wikipedia.org/wiki/Second-generation_programming_language) is [assembly language](https://en.wikipedia.org/wiki/Assembly_language).[[45]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160-48) Assembly language allows the programmer to use [mnemonic](https://en.wikipedia.org/wiki/Assembly_language#Mnemonics) instructions instead of remembering instruction numbers. An [assembler](https://en.wikipedia.org/wiki/Assembler_(computing)) translates each assembly language mnemonic into its machine language number. For example, on the PDP-11, the operation 24576 can be referenced as ADD in the source code.[[46]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch7-p399-49) The four basic arithmetic operations have assembly instructions like ADD, SUB, MUL, and DIV.[[46]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch7-p399-49) Computers also have instructions like DW (Define [Word](https://en.wikipedia.org/wiki/Word_(computer_architecture))) to reserve [memory](https://en.wikipedia.org/wiki/Random-access_memory) cells. Then the MOV instruction can copy [integers](https://en.wikipedia.org/wiki/Integer) between [registers](https://en.wikipedia.org/wiki/Processor_register) and memory.
The basic structure of an assembly language statement is a label, [operation](https://en.wikipedia.org/wiki/Operation_(mathematics)), [operand](https://en.wikipedia.org/wiki/Operand), and comment.[[47]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch7-p400-50)
Labels allow the programmer to work with [variable names](https://en.wikipedia.org/wiki/Variable_(computer_science)). The assembler will later translate labels into physical [memory addresses](https://en.wikipedia.org/wiki/Memory_address).
Operations allow the programmer to work with mnemonics. The assembler will later translate mnemonics into instruction numbers.
Operands tell the assembler which data the operation will process.
Comments allow the programmer to articulate a narrative because the instructions alone are vague.
The key characteristic of an assembly language program is it forms a one-to-one mapping to its corresponding machine language target.[[48]](https://en.wikipedia.org/wiki/Computer_program#cite_note-sco-ch7-p398-51)
The [third generation of programming language](https://en.wikipedia.org/wiki/Third-generation_programming_language) uses [compilers](https://en.wikipedia.org/wiki/Compiler) and [interpreters](https://en.wikipedia.org/wiki/Interpreter_(computing)) to execute computer programs. The distinguishing feature of a third generation language is its independence from particular hardware.[[49]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-26-52) Early languages include [Fortran](https://en.wikipedia.org/wiki/Fortran) (1958), [COBOL](https://en.wikipedia.org/wiki/COBOL) (1959), [ALGOL](https://en.wikipedia.org/wiki/ALGOL) (1960), and [BASIC](https://en.wikipedia.org/wiki/BASIC) (1964).[[45]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160-48) In 1973, the [C programming language](https://en.wikipedia.org/wiki/C_(programming_language)) emerged as a [high-level language](https://en.wikipedia.org/wiki/High-level_programming_language) that produced efficient machine language instructions.[[50]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl_3rd-ch2-37-53) Whereas third-generation languages historically generated many machine instructions for each statement,[[51]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160_quote1-54) C has statements that may generate a single machine instruction.[[d]](https://en.wikipedia.org/wiki/Computer_program#cite_note-55) Moreover, an [optimizing compiler](https://en.wikipedia.org/wiki/Optimizing_compiler) might overrule the programmer and produce fewer machine instructions than statements. Today, an entire [paradigm](https://en.wikipedia.org/wiki/Programming_paradigm) of languages fill the [imperative](https://en.wikipedia.org/wiki/Imperative_programming), third generation spectrum.
The [fourth generation of programming language](https://en.wikipedia.org/wiki/Fourth-generation_programming_language) emphasizes what output results are desired, rather than how programming statements should be constructed.[[45]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160-48) [Declarative languages](https://en.wikipedia.org/wiki/Declarative_programming) attempt to limit [side effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science)) and allow programmers to write code with relatively few errors.[[45]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160-48) One popular fourth generation language is called [Structured Query Language](https://en.wikipedia.org/wiki/SQL) (SQL).[[45]](https://en.wikipedia.org/wiki/Computer_program#cite_note-pis-ch4-p160-48) [Database](https://en.wikipedia.org/wiki/Database) developers no longer need to process each database record one at a time. Also, a simple statement can generate output records without having to understand how they are retrieved.

## Imperative languages

Main article: [Imperative programming](https://en.wikipedia.org/wiki/Imperative_programming)

Imperative languages specify a sequential [algorithm](https://en.wikipedia.org/wiki/Algorithm#Computer_algorithm) using [declarations](https://en.wikipedia.org/wiki/Declaration_(computer_programming)), [expressions](https://en.wikipedia.org/wiki/Expression_(computer_science)), and [statements](https://en.wikipedia.org/wiki/Statement_(computer_science)):[[52]](https://en.wikipedia.org/wiki/Computer_program#cite_note-cpl-ch4-75-56)

A declaration introduces a [variable](https://en.wikipedia.org/wiki/Variable_(programming)) name to the computer program and assigns it to a [datatype](https://en.wikipedia.org/wiki/Datatype)[[53]](https://en.wikipedia.org/wiki/Computer_program#cite_note-stroustrup-ch2-40-57) – for example: var x: integer;
An expression yields a value – for example: 2 + 2 yields 4
A statement might [assign](https://en.wikipedia.org/wiki/Assignment_(computer_science)) an expression to a variable or use the value of a variable to alter the program's [control flow](https://en.wikipedia.org/wiki/Control_flow) – for example: x := 2 + 2; [if](https://en.wikipedia.org/wiki/Conditional_(computer_programming)#If%E2%80%93then(%E2%80%93else)) x = 4 then do_something();
Fortran
FORTRAN (1958) was unveiled as "The IBM Mathematical FORmula TRANslating system." It was designed for scientific calculations, without string handling facilities. Along with declarations, expressions, and statements, it supported:

arrays.
subroutines.
"do" loops.
It succeeded because:

programming and debugging costs were below computer running costs.
it was supported by IBM.
applications at the time were scientific.[54]
However, non-IBM vendors also wrote Fortran compilers, but with a syntax that would likely fail IBM's compiler.[54] The American National Standards Institute (ANSI) developed the first Fortran standard in 1966. In 1978, Fortran 77 became the standard until 1991. Fortran 90 supports:

records.
pointers to arrays.
COBOL
COBOL (1959) stands for "COmmon Business Oriented Language." Fortran manipulated symbols. It was soon realized that symbols did not need to be numbers, so [string](https://en.wikipedia.org/wiki/String_(computer_science))s were introduced.[55] The US Department of Defense influenced COBOL's development, with Grace Hopper being a major contributor. The [statements](https://en.wikipedia.org/wiki/Statement_(computer_science)) were English-like and verbose. The goal was to design a language so managers could read the programs. However, the lack of structured statements hindered this goal.[56]

COBOL's development was tightly controlled, so dialects did not emerge to require ANSI standards. As a consequence, it was not changed for 15 years until 1974. The 1990s version did make consequential changes, like object-oriented programming.[56]

Algol
ALGOL (1960) stands for "ALGOrithmic Language." It had a profound influence on programming language design.[57] Emerging from a committee of European and American programming language experts, it used standard mathematical notation and had a readable, structured design. Algol was first to define its syntax using the Backus–Naur form.[57] This led to syntax-directed compilers. It added features like:

block structure, where variables were local to their block.
[arrays](https://en.wikipedia.org/wiki/Array_data_structure) with variable bounds.
"for" loops.
functions.
recursion.[57]
Algol's direct descendants include Pascal, Modula-2, Ada, Delphi and Oberon on one branch. On another branch the descendants include C, C++ and Java.[57]

## Basic

BASIC (1964) stands for "Beginner's All-Purpose Symbolic Instruction Code." It was developed at Dartmouth College for all of their students to learn.[7] If a student did not go on to a more powerful language, the student would still remember Basic.[7] A Basic interpreter was installed in the microcomputers manufactured in the late 1970s. As the microcomputer industry grew, so did the language.[7]

Basic pioneered the interactive session.[7] It offered operating system commands within its environment:

The 'new' command created an empty slate.
Statements evaluated immediately.
Statements could be programmed by preceding them with a line number.
The 'list' command displayed the program.
The 'run' command executed the program.
However, the Basic syntax was too simple for large programs.[7] Recent dialects added structure and object-oriented extensions. Microsoft's Visual Basic is still widely used and produces a graphical user interface.[6]

## C

C programming language (1973) got its name because the language BCPL was replaced with B, and AT&T Bell Labs called the next version "C." Its purpose was to write the UNIX operating system.[50] C is a relatively small language, making it easy to write compilers. Its growth mirrored the hardware growth in the 1980s.[50] Its growth also was because it has the facilities of assembly language, but uses a high-level syntax. It added advanced features like:

inline assembler.
arithmetic on [pointers](https://en.wikipedia.org/wiki/Pointer_(computer_programming)).
pointers to functions.
bit operations.
freely combining complex operators.[50]

