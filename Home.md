Como configurar un proyecto para utilizar UVM

Como dice la documentación para DSIM Desktop [how-to-use-uvm-in-dsim-desktop](https://help.metrics.ca/support/solutions/articles/154000154284-how-to-use-uvm-in-dsim-desktop) se debe agregar a todos los archivos que requieran UVM el siguiente código

`include "uvm_macros.svh"
import uvm_pkg::*;

Luego para cada archivo declarado en "Library COnfiguration" se le debe agregar la versión de UVM que se va a utilizar por ejemplo: "-uvm 1.2" para un archivo tipo driver:

