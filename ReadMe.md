
# Open-TEE #

#### Customizable open source Rugby Kicking Tee  ####

## Description ##

The goal of this project is to develop an open-source customizable kicking tee for rugby player 

Inclinaison, height and width are configurable and can be adapted.

Here three default configuration of the height : 
1. **Low Cut (LC)** 
2. **Mid Cut (MC)** 
3. **High Cut (HC)** 
 
<div align="center">
  <img src="./img/render_LC.png" alt="Open-TEE-LC" width="35%"/>
  <img src="./img/render_MC.png" alt="Open-TEE-MC" width="34%"/>
  <img src="./img/render_HC.png" alt="Open-TEE-HC" width="29%"/>
</div>

- The `.sc` model in `./cao/` already contain 3 different configurations : 

    - HC (High Cut) : 112 mm
    - MC (Mid Cut)  : 92 mm 
    - LC (Low Cut)  : 76 mm

- The `./export/` folder contain export 3d models of each existing 
configuration (HC, MC, LC) as `.stl` format 

- The `./slice/` folder contain the ready to print files for each existing 
configuration (HC, MC, LC) as `.3mf` file

## Tests ##

TPU-95 is used for the frist printing tests. Here some images of the results for the defautls configuartions :   

1. **Low Cut (LC)**
2. **Mid Cut (MC)**
3. **High Cut (HC)**

<div align="center">
    <img src="./img/print-LC.jpeg" alt="print-LC.jpeg" width="75%"/> 
    <img src="./img/print-MC.jpeg" alt="print_MC.jpg" width="75%" /> 
    <img src="./img/print-HC.jpeg" alt="print-HC.jpeg" width="75%"/> 
</div>

## References ##

Rugby Bricks : https://rugbybricks.com/en-eu/collections/kicking-tees


