## Multicore (MC) Projects
Useful links:
* [LPC43XX Multicore Applications](https://community.nxp.com/thread/390661)

### Create MC Projects
Procedure needed to create LPC4370 compatible m4-m0sub multicore projects in MCUXpresso 11.1.1.
Import LPCOpen libaries:
* File > Import > Existing projects into workspace > From file archive 
* Select latest LPCOpen archive (e.g. `lpcopen_3_02_lpcxpresso_link2_4370.zip`)
* Select useful projects:
   * `lpc_chip_43xx`
   * `lpc_chip_43xx_m0`
   * `lpc_board_nxp_lpclink2_4370`
   * `lpc_board_nxp_lpclink2_4370_m0`

Create m0sub project:
* File > New > Project > MCUXpresso IDE > New C/C++ Project
* Select Preinstalled MCU: LPC4370-M0
* Choose wizard: LPC43XX Multicore M0SUB, LPCOpen - C Project
* Set project name
* Select LPCOpen Chip Library Project `lpc_chip_43xx_m0`
* Select LPCOpen Board Library Project `lpc_board_nxp_lpclink2_4370_m0`
* Check "Create 'inc' directory and add to path"
* Adjust Memory Configuration (e.g. I delete everything except `RamM0Sub16` and `RamM0Sub2`) 
* Finish
* Check that it builds correctly

Update paths to work with latest LPCOpen:
* Properties > C/C++ Build > Settings
    * MCU C Compiler > Inlcudes:
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/config_43xx_m0sub}"`
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/usbd_rom}"`
    * MCU Assembler > General:
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/config_43xx_m0sub}"`
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/usbd_rom}"`

Create m4 project:
* File > New > Project > MCUXpresso IDE > New C/C++ Project
* Select Preinstalled MCU: LPC4370
* Choose wizard: LPC43XX Multicore M4, LPCOpen - C Project
* Set project name
* Select LPCOpen Chip Library Project `lpc_chip_43xx`
* Select LPCOpen Board Library Project `lpc_board_nxp_lpclink2_4370`
* Check "Create 'inc' directory and add to path"
* Adjust Memory Configuration
  * Add Flash: Name SPIFI, Location 0x14000000, Size 0x400000 and I move it to the last position, driver `LPC18_43_SPIFI_GENERIC.cfx` from `/usr/local/mcuxpressoide-11.1.1_3241/ide/plugins/com.nxp.mcuxpresso.tools.bin.linux_11.1.0.202002241259/binaries/Flash`
* Select companion m0sub project 8the one created before)
* Finish
* Check that it builds correctly

As with m0 project, update paths to work with latest LPCOpen:
* Properties > C/C++ Build > Settings
    * MCU C Compiler > Inlcudes:
        * Add `"${workspace_loc:/lpc_chip_43xx/inc/config_43xx}"`
        * `"${workspace_loc:/lpc_chip_43xx/inc/usbd_rom}"`
    * MCU Assembler > General:
        * Add `"${workspace_loc:/lpc_chip_43xx/inc/config_43xx}"`
        * `"${workspace_loc:/lpc_chip_43xx/inc/usbd_rom}"`

### Debug MC Projects
* Select `Attach to a running target using LinkServer` for the m0sub project (LS icon in Quickstart Panel > Debug your project)
* Debug m4 prj: Select `JTAG` (it will stop)
* Debug m0 prj: Select `->TDO`
* Resume all debug sessions (twice, since after the firs time is the m0 that stops)

## MC Projects using M0APP
Project creation is the same as with M0SUB, with the corresponding path correctly updated.
Update paths to work with latest LPCOpen:
* Properties > C/C++ Build > Settings
    * MCU C Compiler > Inlcudes:
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/config_43xx_m0app}"`
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/usbd_rom}"`
    * MCU Assembler > General:
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/config_43xx_m0app}"`
        * `"${workspace_loc:/lpc_chip_43xx_m0/inc/usbd_rom}"`

Some more problems arise due to the fact that M0APP is not an isolated subsystem like m0sub: configurations of m0app and m4 project must agree on where m0app code should be placed.

### Run from SPIFI
By default m4 tries to run m0app from RAM2. In case we want to run both m4 and m0app from SPIFI it is necessary to split the SPIFI region in two: BankA will be for m4 code and BankB for m0app code.

Configure BANKB in m0app:
* Properties > C/C++ Build > MCU Settings
    * Add FLASH: `Name: BankB Location 0x1B000000 Size 0x80000` (~512KB)

Configure BANKA and BANKB in m4:
* Properties > C/C++ Build > MCU Settings
    * Add FLASH: `Name: BankA Location 0x1A000000 Size 0x80000` (~512KB)
    * Add FLASH: `Name: BankB Location 0x1B000000 Size 0x80000` (~512KB)
* Properties > C/C++ Build > Settings > Multicore
    * For Master Memory Region select `BankB`

Note that by default, for each project, code is placed and executed from the first FLASH location in memory map.

### Debug M0APP MC Projects
* m4 prj: hit `Debug` 
* m4 prj: Select `JTAG` (it will stop)
* m0 prj: Select `Attach to a running target using LinkServer` (LS icon in Quickstart Panel > Debug your project)
* m0 prj: Select `->TDO`
Two debug sessions will appear in the `Debug` tab, one for the master and one for the slave.
* Hit Resume (F8): it will stop at main in m0
* Hit Resume (F8)
