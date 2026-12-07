![TESTYARD](.img/TESTYARD_v1.svg)

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Setup instruction for testyard and hammer for the CAD's servers](#setup-instruction-for-testyard-and-hammer-for-the-cads-servers)
- [EDA tools setup](#eda-tools-setup)
- [Compile the tests](#compile-the-tests)
  - [Compiling additional tests (SBSTs)](#compiling-additional-tests-sbsts)
- [Simulating the RTL](#simulating-the-rtl)
  - [From sims/vcs](#from-simsvcs)
  - [From vlsi](#from-vlsi)
- [Synthesis](#synthesis)
- [Static timing analysis](#static-timing-analysis)
- [Simulating the Gate-level](#simulating-the-gate-level)
- [Fault simulation](#fault-simulation)
  - [Fault models](#fault-models)
  - [Auto-update the program counter from which the VC-Z01X injection shall start](#auto-update-the-program-counter-from-which-the-vc-z01x-injection-shall-start)
  - [Fault Simulating the RTL-level](#fault-simulating-the-rtl-level)
  - [Fault Simulating the Gate-level](#fault-simulating-the-gate-level)
  - [The FSIM folder in VLSI](#the-fsim-folder-in-vlsi)
  - [Notes and Caveats](#notes-and-caveats)
- [ATPG (Automatic Test Pattern Generation)](#atpg-automatic-test-pattern-generation)
  - [Running ATPG](#running-atpg)
  - [Fault models](#fault-models-1)
  - [Custom patterns and faults files](#custom-patterns-and-faults-files)
  - [Configuring ATPG](#configuring-atpg)
- [Useful information](#useful-information)
  - [Reuse ATPG fault list for functional fault simulation](#reuse-atpg-fault-list-for-functional-fault-simulation)
- [Notes on Specific Designs](#notes-on-specific-designs)
- [Using Hammer with custom designs (without Chipyard)](#using-hammer-with-custom-designs-without-chipyard)
  - [Input YAML files](#input-yaml-files)
  - [Running with make](#running-with-make)
  - [Calling Hammer directly](#calling-hammer-directly)
  - [Fault simulation with your own testbench](#fault-simulation-with-your-own-testbench)
- [Contacts](#contacts)

---

# Setup instruction for testyard and hammer for the CAD's servers
This is a guide for using the designs in the testyard framework and synthesize them using a custom library.

> **_NOTE:_** We DO NOT CARE  about the PAR (Place and Route) since it is not the focus of our research. Thus, those flows may not work (we try our best, as always).

In order to setup the environment for running testyard (simulation and synthesis) you need to obseerve the following steps:

In the following ``git clone`` commands, it is assumed that SSH-keys are configured. If you just want to use the repositories, please substitute every ``git clone git@github.com:cad-polito-it/REPO_TO_DOWNLOAD.git`` with ``git clone https://github.com/cad-polito-it/REPO_TO_DOWNLOAD``.

1. Download the hammer repository 
    ```bash 
    $ git clone git@github.com:cad-polito-it/hammer.git
    $ cd hammer 
    $ git checkout working/cad_servers
    ```
2. Install conda environment from ``$HOME`` dir (You **need** an active internet connection):
    ```bash
    cd ~
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    bash Miniconda3-latest-Linux-x86_64.sh  
    rm -f Miniconda3-latest-Linux-x86_64.sh  
    ``` 
    You may need to export the binaries path (you can add the following line in your ``.bashrc``)
    ```bash
    export PATH=${PATH}:${HOME}/miniconda3/bin/                                    
    ```
    Please check if ``conda-lock`` is available:
   ```bash
   which conda-lock
   ```
   If it is not available install it:
   ```bash
   conda install conda-forge::conda-lock
   ```
   Before continuing the installation, you may need to activte the base conda env:
   ```bash
   source ${HOME}/miniconda3/bin/activate
   ```
   
4. Download the testyard repository  
    ```bash 
    $ git clone git@github.com:cad-polito-it/testyard.git
    $ cd testyard
    $ git checkout working/cad_servers
    ```

5. Install the neeeded tools for testyard by running 
    ```bash 
    $ cd testyard 
    $ ./scripts/build-setup.sh riscv-tools -s 6 -s 7 -s 8 -s 9 
    ```
    You do not need all the tools, just the basic ones and converters from chisel to verilog.

    **It may take a while** 

    **Now you can activate your conda environment by sourcing the env.sh file in the testyard folder**


6. Download the OpenRoad repository for generating technology-related rams 
    ```bash 
    cd ~
    git clone --recursive https://github.com/The-OpenROAD-Project/OpenROAD.git 
    echo "export OPENROAD=~/OpenROAD" >> ~/testyard/env.sh
    conda create -c litex-hub --prefix ~/.conda-openroad openroad=2.0_7070_g0264023b6
    conda create -c litex-hub --prefix ~/.conda-klayout klayout=0.28.5_98_g87e2def28
    conda create -c litex-hub --prefix ~/.conda-signoff magic=8.3.376_0_g5e5879c netgen=1.5.250_0_g178b172
    ```
    **Note the APPEND to the ``env.sh`` file !**

    **Add the conda environments to the PATH**
    ```bash 
    export PATH=${PATH}:~/.conda-openroad/bin:~/.conda-klayout/bin:~/.conda-signoff/bin
    ```
   OR Add the following YAML keys to the top of env.yml to specify the locations of the tool binaries. Note that this is not required if the tools are already on your PATH.
   ```yaml
    # all ~ should be replaced with absolute paths to these directories
    # tool binary paths
    synthesis.yosys.yosys_bin: ~/.conda-yosys/bin/yosys
    par.openroad.openroad_bin: ~/.conda-openroad/bin/openroad
    par.openroad.klayout_bin: ~/.conda-klayout/bin/klayout  # binary that OpenROAD calls for final GDS writeout
    drc.klayout.klayout_bin: ~/.conda-klayout/bin/klayout   # binary that runs for DRC step
    drc.magic.magic_bin: ~/.conda-signoff/bin/magic
    lvs.netgen.netgen_bin: ~/.conda-signoff/bin/netgen
   ```

    **This is a hard hack for the moment**
7. Install and use the specific patched hammer version (**IMPORTANT**):
   ```bash 
    cd testyard/vlsi/
    ./install_plugins.sh hammer_root_dir
    ```
    
8. In order to use the ASAP7 technology library, you need to install `gdstk` or `gdspy`.
    Either the `gdstk` or `gdspy` GDS manipulation utility is required for 4x database downscaling. `gdstk` (available [here on GitHub](https://github.com/heitzmann/gdstk), version >0.6) is highly recommended; however, because it is more difficult to install, `gdspy` (available [here on Github](https://github.com/heitzmann/gdspy/releases), specifically version 1.4 can also be used instead, but it is much slower.
    You can install `gdstk` as following:
    ```bash 
    $ cd testyard 
    $ source env.sh 
    $ conda install conda-forge::gdstk
    ```

Please also refer to:
-   [Hammer Docs](https://hammer-vlsi.readthedocs.io/)
-   [Chipyard setup docs](https://chipyard.readthedocs.io/en/latest/Chipyard-Basics/Initial-Repo-Setup.html)
-   [Chipyard docs](https://chipyard.readthedocs.io/en/latest/index.html)


# EDA tools setup

The commercial EDA tools used by this flow are made available by the [``eda_tools_setup``](./eda_tools_setup) script, which loads the licence and the tool versions through environment modules (``module load``).

**Source** it (do not execute it, otherwise the settings are lost with the subshell) in every new shell, after ``env.sh``:
```bash
$ cd testyard
$ source env.sh
$ source eda_tools_setup
```

Hammer builds the path of most tool binaries from [``vlsi/example-tools.yml``](./vlsi/example-tools.yml) (``synopsys.synopsys_home`` and the ``version`` keys). Keep the versions in that file aligned with the ones loaded by ``eda_tools_setup``.

> [!IMPORTANT]
$ cd testyard
> **On a different server, adapt BOTH files:**
>
> - [``eda_tools_setup``](./eda_tools_setup): the module names and versions to load.
> - [``vlsi/example-tools.yml``](./vlsi/example-tools.yml): the installation paths, tool versions and licence settings.


# Technology Libraries Setup
For PDK you should download them and then set the installation path in technology file ``vlsi/technology/yourTech``:
```yaml
# Technology Setup
vlsi.core.technology: "hammer.technology.cnfet5"
# Technology files installation directory
technology.cnfet5.install_dir: "/path/to/your/technology/library/"
```

Currently available Tehcnology library:
- [ASAP7](https://github.com/The-OpenROAD-Project/asap7) 
- [CNFET5](https://github.com/uec-hpc-lab/CNFET-OCL/tree/main) 
- [CNFET7](https://github.com/uec-hpc-lab/CNFET-OCL/tree/main) 
- [NANGATE15](https://si2.org/open-cell-and-free-pdk-libraries/)
- [NANGATE45](https://si2.org/open-cell-and-free-pdk-libraries/)

You can set the used technology library by acting on the ``technology_name`` variable:
```bash 
$ make syn benchmark=rocket technology_name=asap7
```
It will use the ASAP7 technology library instead of the NANGATE45

> **_NOTE:_** SRAMS can be generated by a generic generator in hammer! 
> In technology file (in ``vlsi/technology`` dir):  
> ```yaml
> # For generating fake srams
> vlsi.core.sram_generator_tool: "hammer.sram_generator.generic_generator"
> ```

> **_NOTE:_** For CNFET technology library, the Design for Testability insertion is not available (scan flip-flops are not present in the library)!

Please refer to: [Hammer Docs](https://hammer-vlsi.readthedocs.io/)

# Compile the tests
For compiling a set of hello world applications:

```bash
$ cd testyard
$ cd tests
$ cmake .
$ make 
```


## Compiling additional tests (SBSTs)
For compiling custom SBSTs you can:
- Add an additional folder named sbst1
- Add in the ``tests/CMakeLists.txt`` the libe ``add_subdirectory(sbst1)``
- Add/Modify the ``tests/sbst1/CMakeLists.txt`` accordingly.
- Add/Modify source files.

You can see an example in the ``tests/sbst`` folder.

For example:
```bash 
$ cd tests
$ cmake .
$ make sbst1
```
You will find the executable in ``tests/sbst1/`` named ``sbst1.riscv``

# Simulating the RTL 
The RTL can be generated and simulated from two places:

- ``sims/vcs``: the plain Chipyard flow, where the design is selected with ``CONFIG``.
- ``vlsi``: the Hammer flow, where the design is selected with ``benchmark``.

In both cases, [compile the program](#compile-the-tests) first.

## From sims/vcs

For running a simulation for a given configuration in [``variables.mk``](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/variables.mk) and a specified program (BINARY var points to the compiled program) from tests folder:
```bash 
$ cd testyard
$ cd sims/vcs
$ make verilog CONFIG=SmallBoomV3Config
$ make run-binary BINARY=../../tests/hello.riscv CONFIG=SmallBoomV3Config LOADMEM=1
```
It generates the verilog files (in ``sims/vcs/generated-src``) and runs the binary.

## From vlsi

The same can be done from the ``vlsi`` folder, using the benchmark names defined in [``benchmarks.mk``](./vlsi/benchmarks.mk):
```bash 
$ cd testyard
$ cd vlsi
$ export TEST_PATH=$(realpath ../tests/hello.riscv)
# Only generate the RTL
$ make verilog benchmark=rocket
# Simulate the RTL (it generates the RTL first, if needed)
$ make sim-rtl benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
# Same, dumping the waveforms
$ make sim-rtl-debug benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
```
The verilog files are generated in ``vlsi/generated-src-<technology_name>``, while the simulation runs in the ``sim-rtl-rundir`` folder of the build directory.

> **_NOTE:_** From ``vlsi``, ``BINARY`` must be an absolute path and ``LOADMEM`` must be set to the path of the program. ``LOADMEM=1`` works only from ``sims/vcs``.

# Synthesis 

For generating the files for the synthesis using the technology and deesign files defined in [``benchmarks.mk``](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/vlsi/benchmarks.mk) file:
```bash 
$ cd vlsi
$ make buildfile benchmark=rocket
```

For running the synthesis:
```bash 
$ cd vlsi
$ make syn benchmark=rocket
```
For modifying the synthesis script you can add hook pre/post/substitute for the steps.

# Static timing analysis 

For generating Static timing analysis reports (including slack-based report for generating small delay faults):
```bash 
$ cd vlsi
$ make timing-syn benchmark=rocket
```

The file used for both the ATPG and FSIM flow for the Small Delay Faults is ``build_dir/timing-syn-rundir/reports/report_global_slack.rpt``. 

# Simulating the Gate-level
For running post synthesis simulation:
```bash 
$ cd vlsi
$ export TEST_PATH=absolute_path/tests/hello.riscv
$ make sim-syn benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
```
**Note: You need the absolute path for the BINARY!**

For running post synthesis simulation and dumping the FSBD/EVCD:
```bash 
$ cd vlsi
$ export TEST_PATH=absolute_path/tests/hello.riscv
$ make sim-syn-debug benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
```

If you want to use a GUI for visualizing the waveforms (espeecially in debug mode), you must export the following variable:

```bash 
export SIM_USE_GUI=true
```
Or you can use GTKWave for opening the waveforms.

# Fault simulation

For fault simulation, vc-zoix is used. Under vlsi/fsim-utilities the sff files, strobe and tcl for fault simulation are present. Modify only the SystemVerilog strobe file and the sff files. Modify the ```FAULT_MODEL_FSIM``` in the fsim.mk file to choose between the 3 available fault models.


## Fault models

The currently available fault models are (for atpg and fsim):
- **Stuck-at fault (SAF)**: specify ``FAULT_MODEL=saf``
- **Transition delay fault (TDF)**: specify ``FAULT_MODEL=tdf``
- **Small Delay faults (SDF)**: specify ``FAULT_MODEL=sdf``
- **Transient faults (TRN)**: specify ``FAULT_MODEL=tn`` (only for functional fault simulation)

## Auto-update the program counter from which the VC-Z01X injection shall start

The script `vlsi/fsim/strobe/find_injection_label.py` can automatically set the address used by `START_INJECTION` in `vlsi/fsim/strobe/strobe_rocket.sv`.

Given a RISC-V ELF/binary and a label substring, it:
- runs RISC-V objdump (`-t`) on the binary,
- finds the symbol containing the label,
- rewrites `START_INJECTION` with the resolved address.

Example:
```bash
$ cd testyard
$ python3 vlsi/fsim/strobe/find_injection_label.py tests/hello.riscv main
```

Using a custom objdump binary and strobe file:
```bash
$ python3 vlsi/fsim/strobe/find_injection_label.py tests/hello.riscv main --objdump riscv64-unknown-linux-gnu-objdump --strobe-file vlsi/fsim/strobe/strobe_rocket.sv
```

If multiple symbols match, the script exits and prints candidate symbols so you can pass a more specific label. 
```bash
$ make fsim-syn benchmark=rocket START_INJECTION_LABEL=0x80000230
```

## Fault Simulating the RTL-level
For running RTL-Level fault simulation:
```bash 
$ cd vlsi
$ export TEST_PATH=absolute_path/tests/hello.riscv
$ make fsim-rtl benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
```

## Fault Simulating the Gate-level
For running post synthesis fault simulation:
```bash 
$ cd vlsi
$ export TEST_PATH=absolute_path/tests/hello.riscv
$ make fsim-syn benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
```

You can reuse fault list from the ATPG step (see next section for more details):
```bash 
$ cd vlsi
$ export TEST_PATH=absolute_path/tests/hello.riscv
$ make fsim-syn benchmark=rocket BINARY=${TEST_PATH} LOADMEM=${TEST_PATH} STANDARD_FAULT_FORMAT=/path/to/atpg_fault_list
```

> **_NOTE:_** For functional fault simulation of delay-based fault models the testbench clock period must be overwritten by the synthesis clock defined in the yaml file instead of the clock defined in the makefiles, in nanoseconds (without including the unit of measure):
> ```bash 
> $ cd vlsi
> $ export TEST_PATH=absolute_path/tests/hello.riscv
> $ make fsim-syn benchmark=rocket CLOCK_PERIOD=SYNTHESIS_CLOCK BINARY=${TEST_PATH} LOADMEM=${TEST_PATH} STANDARD_FAULT_FORMAT=/path/to/atpg_fault_list FSIM_CONF_FILE=vlsi_dir/fsim/example-fsim-rocket-sdf.yml 
> ```

You can increase the timeout cycles by setting the ``TIMEOUT_CYCLES=xx`` in the CLI (as for the ``CLOCK_PERIOD``). 
Their default values are:
* ``TIMEOUT_CYCLES=10000000`` in [./variables.mk](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/variables.mk)
* ``CLOCK_PERIOD=1`` nanosecond in  [./sims/common-sim-flags.mk](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/sims/common-sim-flags.mk)

You can use a custom TCL script for your fault simulation campaign, for example:
```bash
$ cd vlsi
$ export TEST_PATH=absolute_path/tests/hello.riscv
$ make fsim-syn benchmark=rocket FSIM_CAMPAIGN_TCL=vlsi_dir/fsim/script/fsim_sdf.tcl BINARY=${TEST_PATH} LOADMEM=${TEST_PATH} STANDARD_FAULT_FORMAT=/path/to/atpg_fault_list CLOCK_PERIOD=SYNTHESIS_CLOCK FSIM_CONF_FILE=vlsi_dir/fsim/example-fsim-rocket-sdf.yml FAULT_MODEL=sdf
```
## The FSIM folder in VLSI 

This repository packages fault-simulation collateral (fault lists, Tcl runtime scripts, and strobe logic) that can be consumed by Hammer:
- `fault_list/`
  - Pre-generated fault-definition files (`*.sff`) used by Zoix/VC FSim campaigns.
  - Includes examples for different fault models:
    - `gen_saf_*.sff`: stuck-at faults
    - `gen_tdf_*.sff`: transition-delay faults
    - `gen_tf_*.sff`: timing-window style generation

- `script/`
  - Tcl scripts that execute or assist fault simulation campaigns.
  - `fsim.tcl`: primary campaign runtime (concurrent run, fallback serial run, summary and hierarchical reports).

- `strobe/`
  - SystemVerilog strobe modules with `$fs_inject` and `$fs_strobe` hooks.
  - `strobe_rocket.sv`: Rocket-specific strobe and optional label-gated injection.
  - `strobe_boom.sv`, `strobe_boomv4.sv`: BOOM-specific strobe variants.
  - `find_injection_label.py`: utility to extract a symbol address from an ELF and patch `START_INJECTION_LABEL` in `strobe_rocket.sv`.

- `example-fsim-*.yml`
  - Example high-level input configs (`fsim.inputs`) for SAF/TDF/SDF style setups.
  - These describe fault locations, coverage formulae, optional elaboration flags, strobe modules, and constraints.

You can use the provided `example-fsim-*.yml` files as templates to create your own input configurations for different fault models and DUTs. The YAML format allows you to specify various parameters such as the fault list file, strobe module, coverage formula, and any additional constraints or filters for fault locations. Make sure to adjust the paths and parameters according to your specific design and verification needs.

You can use your custom strobe files, fault lists by passing the appropriate variables to the make command. In this case, the fault list definitions in the yml **are ignored**, for example:

```bash
$ make fsim \
    FSIM_INPUTS=example-fsim-saf.yml \
    FSIM_STROBE=strobe_rocket.sv \
    FSIM_FAULT_LIST=fault_list/gen_saf_rocket.sff
```

## Notes and Caveats

- Hierarchical paths in YAML/SFF/strobe files are design-specific (`ChipTop...`). Update if your elaborated hierarchy differs.
- `strobe_rocket.sv` depends on `wb_reg_pc` path and the `START_INJECTION_LABEL` macro; verify signal naming in your build.
- Keep fault location filters (`exclude: True/False`) aligned between your YAML and generated SFF to avoid mismatches.



# ATPG (Automatic Test Pattern Generation)

For ATPG, Synopsys TestMAX is used. The ATPG flow runs on the gate-level netlist produced by synthesis. The configuration is defined in [``atpg.mk``](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/vlsi/atpg.mk) and the tool binary/version in [``example-tools.yml``](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/vlsi/example-tools.yml).

## Running ATPG
For running ATPG on the post-synthesis netlist:
```bash 
$ cd vlsi
$ make atpg-syn benchmark=rocket
```

To re-run only the ATPG step (without re-running synthesis):
```bash 
$ cd vlsi
$ make redo-atpg-syn benchmark=rocket
```

## Fault models

The currently available fault models are (for atpg and fsim):
- **Stuck-at fault (SAF)**: specify ``FAULT_MODEL=saf``
- **Transition delay fault (TDF)**: specify ``FAULT_MODEL=tdf``
- **Small Delay faults (SDF)**: specify ``FAULT_MODEL=sdf``

By default, the fault model is **stuck-at fault (saf)**. To use a different fault model, pass the ``FAULT_MODEL`` variable:
```bash 
$ cd vlsi
$ make atpg-syn benchmark=rocket FAULT_MODEL=tdf
```

> **_NOTE:_** For correctly fault simulating SDF model you must use a timing annotated fault simulation (including standard delay format and slack based report from timing tool)

## Custom patterns and faults files

You can provide a custom patterns file or faults file via the ``PATTERNS_FILE`` and ``FAULTS_FILE`` variables:
```bash 
$ cd vlsi
$ make atpg-syn benchmark=rocket PATTERNS_FILE=path/to/patterns_file FAULTS_FILE=path/to/faults_file
```

> **_NOTE:_** For SDF you must generate the slack based report with a timing tool.

## Configuring ATPG

ATPG-related settings can be configured in [```testyard/vlsi/example-designs/nangate45-commercial.yml```](https://github.com/cad-polito-it/chipyard/blob/working/cad_servers/vlsi/example-designs/nangate45-commercial.yml). The main options are:

```yaml
# Set targeted fault coverage and number of generated test patterns from atpg
atpg:
  target_coverage: 98.5  
  max_test_patterns: 0 # Maximum values (0 = no constraints)

# Args for the "set_drc" command in TestMAX
atpg.testmax.set_drc_args: [""]
# Args for the "run_drc" command in TestMAX
atpg.testmax.run_drc_args: [""]
# Args for the "set_atpg" command in TestMAX (e.g., target coverage)
atpg.testmax.set_atpg_args: [""]
# Args for the "run_atpg" command in TestMAX (e.g., auto compression)
atpg.testmax.run_atpg_args: ["-auto_compression"]
# Args for the "run_fault_sim" command in TestMAX
atpg.testmax.run_fault_sim_args: [""]
# Options for the "stil2verilog" command (STIL and testbench name are already embedded)
atpg.testmax.stil2verilog_options: [""]
# To set the severity of rules during the build in TestMAX
atpg.testmax.build_rules: [
  {"rule_code" : "B5", "severity" : "warning"},
]
# Args for the "add_faults" command in TestMAX
atpg.testmax.add_faults_args: ["-all"]
```

# Useful information
The core unit is at the following hierarchy:

* For RTL-Level:
    ```verilog 
    TestDriver.testHarness.chiptop0.system.tile_prci_domain.element_reset_domain_${CORENAME}.core
    ```

* For Gate-Level:
    ```verilog 
    TestDriver.TestHarness.chiptop0.system.tile_prci_domain.element_reset_domain_${CORE_NAME}.core
    ```
The entire CPU (with branch prediction, fetch unit etc.) is at:
```verilog 
TestDriver.TestHarness.chiptop0.system.tile_prci_domain.element_reset_domain_${CORE_NAME}
```

The core name can have different values (depending on the designs), such as ``rockettile`` or ``boom_tile`` or ``ibex_tile``.

If you would like to execute a single action without runnign additional steps (e.g, in the following case the normal run would run the synthesis as well), you can run:
```bash
make redo-fsim-syn  benchmark=boom-small BINARY=${TEST_PATH} LOADMEM=${TEST_PATH} args="--only_step fsim"
```
> **_NOTE:_** The dependancies must be present.

For different benchmarks please see:
- [./vlsi/benchmarks.mk](https://github.com/cad-polito-it/testyard/blob/working/cad_servers/vlsi/benchmarks.mk)

For avoiding useless RTL generation or yml generation you can set the following variables to null:
``bash 
make redo-fsim-syn HAMMER_D_DEPS="" HAMMER_DEPENDENCIES="" benchmark=boom-small BINARY=${TEST_PATH} LOADMEM=${TEST_PATH}
``

## Reuse ATPG fault list for functional fault simulation
You can reuse the ATPG fault list for a functional fault simulation with the following command:
```bash 
make fsim-syn benchmark=boom-small BINARY=${TEST_PATH} LOADMEM=${TEST_PATH} STANDARD_FAULT_FORMAT=/PATH/to/atpg/fault_listlfa.fau
```
> **_NOTE:_** The fault list can be a custom fault list (fau or standard fault format).

# Notes on Specific Designs

The following designs require special consideration during synthesis and simulation:

* **Ibex Core**: Depending on the configuration, internal RAMs may be present and must be configured as black boxes during synthesis. Additionally, Design for Test (DfT) insertion requires careful routing due to clock gating and pending signals. 
    * Please refer to [this additional script](./vlsi/vlsi-ibex), which adds extra steps to the synthesis and ATPG flows.
    * You need to compile binary in 32-bit with the ``-march=rv32imc_zicsr -mabi=ilp32`` compiler's options (see [CMakeLists.txt](./tests/ibex/CMakeLists.txt) in ``tests/ibex``)
* **NVDLA**: Depending on the configuration, internal RAMs may be present and must be configured as black boxes during synthesis.
    * Please refer to [this additional script](./vlsi/vlsi-nvdla), which adds extra steps to the synthesis and ATPG flows.
* **CVA6**: Depending on the configuration, internal RAMs may be present and must be configured as black boxes during synthesis.
    * Please refer to [this additional script](./vlsi/vlsi-cva6), which adds extra steps to the synthesis and ATPG flows.

# Using Hammer with custom designs (without Chipyard)

The Hammer flow can also be used on your own Verilog/SystemVerilog files, without using Chipyard as design generator. This covers synthesis (with DfT insertion), static timing analysis and ATPG. For fault simulation a testbench must be provided (see [below](#fault-simulation-with-your-own-testbench)).

All the commands of this section are run from the ``vlsi`` folder, after sourcing ``env.sh`` and ``eda_tools_setup``.

## Input YAML files

Hammer is configured only through YAML files. When the same key appears in more than one file, the last file on the command line wins.

| File                 | Option | Content                                              | Needed for         |
|----------------------|--------|------------------------------------------------------|--------------------|
| `env.yml`            | `-e`   | Environment settings (it can be empty)               | All steps          |
| `example-tools.yml`  | `-p`   | Tool plugin of each step, versions, paths, licences  | All steps          |
| `technology/*.yml`   | `-p`   | Technology library and its installation path         | All steps          |
| `my-design.yml`      | `-p`   | Clocks, resets, DfT and ATPG settings                | All steps          |
| `my-inputs.yml`      | `-p`   | Source files and top module                          | Synthesis          |
| `my-atpg.yml`        | `-p`   | Fault model and optional pattern/fault files         | ATPG               |
| `my-fsim.yml`        | `-p`   | Testbench, strobe, faults and coverage               | Fault simulation   |

### Tools
Copy ``example-tools.yml`` and adapt it. The main keys select the plugin used by each step:
```yaml
vlsi.core.build_system: make
vlsi.core.synthesis_tool: "hammer.synthesis.<plugin>"
vlsi.core.timing_tool: "hammer.timing.<plugin>"
vlsi.core.atpg_tool: "hammer.atpg.<plugin>"
vlsi.core.fsim_tool: "hammer.fsim.<plugin>"
vlsi.core.max_threads: 16
# ...followed by the versions, paths and licence keys of each plugin
```

### Technology
For example, ``technology/nangate45.yml``:
```yaml
vlsi.core.technology: "hammer.technology.nangate45"
technology.nangate45.install_dir: "/path/to/your/technology/library/"
```

### Design
For example, ``my-design.yml`` for a module with a ``clk`` and a ``rst`` port (adapt names and values):
```yaml
vlsi.inputs.clocks: [
  {name: "clk", period: "30ns", uncertainty: "2ns"}
]
vlsi.inputs.resets: [
  {name: "rst", active_negated: "false", synchronous: "false"}
]

# DfT insertion
synthesis.dft_insertion: true
synthesis.insert_dft.scan: true
synthesis.insert_dft.bsd: false
synthesis.insert_dft.scan_compression: false
synthesis.insert_dft.memory_wrapper: false
synthesis.dft.scan.style: "multiplexed_flip_flop"
synthesis.dft.scan.chain_count: 1
# exist: false creates the port
synthesis.dft.scan.ports: [
  {"name": "scan_in",  "direction": "in",  "type": "ScanDataIn",  "exist": false},
  {"name": "scan_out", "direction": "out", "type": "ScanDataOut", "exist": false}
]
synthesis.dft.scan.clock_ports: [
  {"name": "clk", "active_state": "1", "timings": ["45", "95"]}
]
synthesis.dft.reset_ports: [
  {"name": "rst", "active_state": "1"}
]

# ATPG
atpg:
  target_coverage: 98.5
  max_test_patterns: 0

# No def file for timing
timing.inputs.def_file: ""
```

> **_NOTE:_** With DfT insertion enabled, the synthesis plugin also declares the JTAG signals on the I/O cells of Chipyard designs (``iocell_jtag_TDI/pad``, etc.). A design without these cells needs its own driver script with a replacement hook for the ``configure_dft`` step.

### Sources
``my-inputs.yml`` lists the design to be synthesized:
```yaml
synthesis.inputs:
  top_module: my_top
  input_files:
    - "/absolute/path/my_top.v"
```

### ATPG
``my-atpg.yml``:
```yaml
atpg.inputs:
  tb_name: ""
  tb_dut: ""
  fault_model: "saf"   # saf, tdf or sdf
  # patterns_file: "/absolute/path/patterns"   # only fault simulate these patterns
  # faults_file: "/absolute/path/faults"       # start from this fault list
```

## Running with make

Setting ``CUSTOM_VLOG`` skips the Chisel/FIRRTL elaboration. The makefiles then write the sources and ATPG YAML files for you, from these variables:

| Variable       | Meaning                                                                    |
|----------------|----------------------------------------------------------------------------|
| `CUSTOM_VLOG`  | Absolute path of the source file(s), space separated                       |
| `VLSI_TOP`     | Name of the top module                                                     |
| `tech_name`    | Technology library (e.g. `nangate45`)                                      |
| `build_dir`    | Folder for the source file list. **It must already exist**                 |
| `DESIGN_CONFS` | Design YAML file, relative to `vlsi` (used by ATPG)                        |
| `INPUT_CONFS`  | All the YAML files given to Hammer: tools, technology and design           |

Do **not** set ``benchmark``. The same variables must be passed to every ``make`` command, so it is convenient to collect them in an array:
```bash 
$ cd vlsi
$ mkdir -p build/my_top-rtl
$ ARGS=(CUSTOM_VLOG="/absolute/path/my_top.v" VLSI_TOP=my_top
        tech_name=nangate45 build_dir=$PWD/build/my_top-rtl
        DESIGN_CONFS=my-design.yml
        INPUT_CONFS="example-tools.yml technology/nangate45.yml my-design.yml")
$ make buildfile  "${ARGS[@]}"
$ make syn        "${ARGS[@]}"
$ make timing-syn "${ARGS[@]}"
$ make atpg-syn   "${ARGS[@]}"
```
The results are in ``vlsi/build/my_top``.

## Calling Hammer directly

The same flow can be run without ``make``, by calling the ``example-vlsi`` driver. Each step reads the outputs of the previous one: the ``syn-to-*`` actions translate the synthesis results into the inputs of the next step.

```bash 
$ cd vlsi
$ export BUILD=$PWD/build/my_top

# Synthesis (with DfT insertion)
$ python3 example-vlsi -e env.yml -p example-tools.yml -p technology/nangate45.yml \
      -p my-design.yml -p my-inputs.yml --obj_dir $BUILD syn

# Static timing analysis
$ python3 example-vlsi -e env.yml -p $BUILD/syn-rundir/syn-output-full.json \
      -o $BUILD/timing-syn-input.json --obj_dir $BUILD syn-to-timing
$ python3 example-vlsi -e env.yml -p $BUILD/timing-syn-input.json \
      --timing_rundir $BUILD/timing-syn-rundir --obj_dir $BUILD timing

# ATPG
$ python3 example-vlsi -e env.yml -p $BUILD/syn-rundir/syn-output-full.json \
      -o $BUILD/atpg-syn-input.json --obj_dir $BUILD syn-to-atpg
$ python3 example-vlsi -e env.yml -p $BUILD/atpg-syn-input.json -p my-design.yml -p my-atpg.yml \
      --atpg_rundir $BUILD/atpg-syn-rundir --obj_dir $BUILD atpg
```
For small delay faults (``fault_model: "sdf"``), add ``-p $BUILD/timing-syn-rundir/timing-output.json`` to the ``atpg`` command.

## Fault simulation with your own testbench

The ``make`` simulation targets are built around the Chipyard testbench, so for a custom design call Hammer directly. You need to provide:

- A **testbench**. In the example below it is the module ``my_tb``, which instantiates the design as ``dut``.
- A **program or stimuli file**. It is mandatory: it names the run and is passed to the simulator as an argument.
- A **campaign script**: copy ``fsim/script/fsim.tcl`` and replace the campaign name ``chiptop0`` with the instance name of your design (``dut``).
- Optionally, a **strobe file** (a module named ``strobe``, stating when faults are injected and where they are observed). If ``strobe_file_name`` is not an existing file, it is generated from ``strobe_modules``.

``my-fsim.yml``:
```yaml
fsim.inputs:
  # Testbench: appended to the netlist coming from synthesis
  input_files: ["/absolute/path/my_tb.sv"]
  input_files_meta: "append"
  tb_name: "my_tb"
  tb_dut: "my_tb.dut"
  campaign_tb_dut: "my_tb.dut"
  options: ["-top", "my_tb"]
  options_meta: "append"
  defines: ["RESET_DELAY=100"]   # used by the generated strobe
  defines_meta: "append"
  timescale: "1ns/10ps"
  benchmarks: ["/absolute/path/stimuli.hex"]

  # Campaign
  campaign_tcl: "/absolute/path/my_fsim.tcl"
  campaign_simv_daidir: "simv.daidir"   # simulator database, keep this value
  strobe_file_name: "none"
  strobe_modules: ["`TOPLEVEL"]
  output_folder: "/absolute/path/fsim-output"

  # Faults: empty means generated from fault_locations
  fault_model: "saf"
  standard_fault_format: ""
  fault_locations: [
    {location: "my_top.**", fault_type: "0,1", type_of_fault_location: "PORT", exclude: False}
  ]
  weights: [ {fault_class: "PT", weight: "1.0"} ]
  test_coverage: "(DD * DD_weight + DT * DT_weight + DE * DE_weight + DF * DF_weight + PD * PD_weight + PT * PT_weight)/(Total)"
  fault_coverage: "(DD * DD_weight + DT * DT_weight + DE * DE_weight + DF * DF_weight + PD * PD_weight + PT * PT_weight)/(Total + UB + UI + UR + UT + UU + UO)"
```

Gate-level fault simulation of the synthesized netlist:
```bash 
$ python3 example-vlsi -e env.yml -p $BUILD/syn-rundir/syn-output-full.json \
      -o $BUILD/fsim-syn-input.json --obj_dir $BUILD syn-to-fsim
$ python3 example-vlsi -e env.yml -p $BUILD/fsim-syn-input.json -p my-fsim.yml \
      --fsim_rundir $BUILD/fsim-syn-rundir --obj_dir $BUILD fsim
```
To reuse the ATPG fault list, set ``standard_fault_format`` to the path of the ``.fau`` file.

# Contacts 
Feel free to contribute with issues, PRs.
You can contact us at:
- Francesco Angione (francesco.angione@polito.it)
- Nicola di Gruttola giardino (nicola,.digruttola@polito.it)
- Gabriele Filipponi (gabriele.filipponi@polito.it)
- Giusy Iaria (giusy.iaria@polito.it)
