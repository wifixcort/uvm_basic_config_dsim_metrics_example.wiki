# Cómo Configurar un Proyecto para Utilizar UVM

Como dice la documentación para DSIM Desktop [how-to-use-uvm-in-dsim-desktop](https://help.metrics.ca/support/solutions/articles/154000154284-how-to-use-uvm-in-dsim-desktop) se debe agregar a todos los archivos que requieran UVM el siguiente código

```systemverilog
`include "uvm_macros.svh"
import uvm_pkg::*;
```systemverilog

Luego para cada archivo declarado en "Library Configuration" se le debe agregar la versión de UVM que se va a utilizar por ejemplo: "-uvm 1.2" para un archivo tipo driver:

![add_uvm_to_driver](https://github.com/wifixcort/uvm_basic_config_dsim_metrics_example/blob/main/img/add_uvm_to_driver.png)

Luego se deben agregar dos configuraciones de simulación:
1. Es la imagen que contiene el proyecto compilado con UVM
2. Agrega el test que se va a utilizar a la imagen anterior y corre el test

En nuestro caso tenemos dos "Library Configuration" que se deben agregar al paso 1 y se vería algo así(el nombre puede ser el que quieran):

![uvm_pre_simulation](https://github.com/wifixcort/uvm_basic_config_dsim_metrics_example/blob/main/img/uvm_pre_simulation.png)

También en la línea de compilación, la imagen no necesariamente se debe llamar "image", por ejemplo se pudo elegir:

```systemverilog
-top TB.top_hvl -L TB -L DUT  -genimage my_uvm_image -uvm 1.2 +acc+b  -waves waves.mxd
```systemverilog

Ahora para el punto 2 vamos a agregar la imagen que se creó y le vamos a especificar cuál test queremos correr:

![uvm_sim](https://github.com/wifixcort/uvm_basic_config_dsim_metrics_example/blob/main/img/uvm_sim.png)


