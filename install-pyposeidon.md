this wiki will guide through the installation of this fork of the pyposeidon package

We want to reproduce the following environment to : 
* mesh automatically using : 
  * jigsaw
  * gmsh
  * oceanmesh 
* model global surface elevation, using : 
   * TELEMAC
   * SCHISM

## install the binaries 

1. clone this fork of pyposeidon 
     
`git clone https://github.com/tomsail/pyPoseidon.git`

2. delete the poetry.lock 

`rm poetry.lock `

3. create a new environment containing only the binaries 

`mamba env create -n name_env -f environments/binary-p3.11.yml`

4. create an environment for the custom package and install the remaining librairies

`python -mvenv .venv`

`source .venv/bin/activate `

`poetry install `


![Screenshot from 2023-12-04 08-25-20](https://github.com/tomsail/pyPoseidon/assets/18373442/236db112-fe7c-4832-bdb0-3ed989b600a7)
![Screenshot from 2023-12-02 22-17-48](https://github.com/tomsail/pyPoseidon/assets/18373442/c1da9a69-9ab3-4b1a-b243-fbcb67fc75e9)
