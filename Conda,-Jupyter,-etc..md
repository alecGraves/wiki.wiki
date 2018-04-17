### Creating conda envs
    conda create -n tfkeras tensorflow keras ipykernel jupyter

### Saving conda envs
    source activate tfkeras
    conda env export > environment.yml

### Loading conda envs from .yml
    conda env create -f environment.yml
    source activate <name in environment.yml>


### Install conda environments for jupyter
    source activate tfkeras
    python -m ipykernel install --user --name tfkeras --display-name "Python (tfkeras)"

### start jupyter:
    python -m jupyter notebook
