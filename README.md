*GlitchForge* is an implementation of an end-to-end fault injection (FI) pipeline.



## Basic components
 \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-

ISA simulator -> Hardware simulator -> fault injection


 \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-

 GlitchForge has a simple linear flow: 
 
 - ISA simulation (Garrison, which you may find a copy of in this repo) to find target instructions for a given attack model.
 - [Hardware simulation](https://github.com/patrick-gould/neorv32) to find timings for those instructions. Also, see [GHDL](https://github.com/ghdl/ghdl). We used version **6.0**.
 - [Clock fault injection](https://github.com/patrick-gould/chipwhisperer) to test the derived timings.

The above links are to the *exact* versions used during testing for this implementation, including scripts and source code added for testing. The latest versions should still work, however, be cautious that some configurations may change (listed below).


## Configurations
- ISA and RTL simulators must agree on memory space layout. For this repository, our implementation uses a Neorv32 on a ICE40 FPGA configured with 64kb RAM and 64kb IMEM.
- The Neorv32 repo in particular must to be configured to have increased memory from the default 32kb. This is already done in each example's makefile.
  - The Neorv32 repo does not always clean build artifacts correctly, which can cause it to ignore configuration changes. Re-cloning the repository should fix this.
- Last, the only external tool needed for this pipeline not noted in the linked repository is GHDL, which is used by the Neorv32 project for RTL co-simulation. It was installed on the test machine using Homebrew, however that method has since be deprecated. You may install it [here](https://github.com/ghdl/ghdl).


## Running project
We will use the VerifyPIN0 program as an example
- ISA simulation (Garrison)
  - cd Garrison
  - pip install -r requirements.txt
  - ./examples/rv32_neorv32_VerifyPIN0/emulate.py
  - **Output:** a list target instructions.


- RTL simulation (GHDL)
  - cd sw/example/verifyPIN0
  - make USER_FLAGS+=-DUART0_SIM_MODE clean_all install sim
    - The time spent simulating the process can be configured in sim/ghdl.sh
    - "DUART0_SIM_MODE" simulates UART output, which speeds up the simulation. If your process does not use UART, don't worry about setting it.
  - **Output:** a full program trace, with timings, in /sim. Pre-computed traces for verifyPIN0 are in sim/verifyPin_Traces/0.


- Fault injection (ChipWhisperer)
  - For this step you **will need** fault injection hardware capable of clock glitching a target.
  - ChipWhisperer requires some set up, see their [instructions](https://chipwhisperer.readthedocs.io/en/latest/installation.html).
  - Connect the Husky to the CW313, connect the ICE40 to the CW313, and finally connect the Husky to your computer via USB.
  - cd ChipWhisperer/
  - jupyter notebook 
    - This will start a server and should open your default browser to http://localhost:8888/tree
  - Select OSU-DEMO-VerifyPIN.ipynb and step though the cells of the notebook using shift-enter.
    - The notebook sweeps a range, going from lowest to highest, centered at a given cycle.
