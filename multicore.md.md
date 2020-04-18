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
* Resum al debug sessions (twice, since after the firs time is the m0 that stops)