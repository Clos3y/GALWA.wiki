# main.py

Presently, this file just runs the genetic algorithm for as many times (generations) as specified in the config file.

# gaclass.py

`gaclass.py` defines the `GeneticAlgorithm` class.

## Attributes

### `max_generation_number`

Stores the maximum number of generations to be tested. 

Data Type is `int`, exclusively.

## Methods

### `run(self)`

Runs the genetic algorithm.

For the number of generations specified, the system first tests if the generation number is `0`: in other words, the original generation. If so, it goes forward with creating the first generation, using the `populate` method of the `Generation` class. It is within this generation that the `Individual` class is instantiated, and the individuals tested.

Data are also saved and plotted on calling `data_saver` and `data_plotter` respectively. The metadata of all generations are also saved and plotted.

### data_saver(self)

Saves the data from the genetic algorithm to lists.

Relevant data that is saved is the individual and their corresponding merit value.

### data_plotter(self)

Plots data onto a new figure, and saves the figure.

This method will attempt to clear the previous figure, if one exists.

# individualclass.py

# generationclass.py