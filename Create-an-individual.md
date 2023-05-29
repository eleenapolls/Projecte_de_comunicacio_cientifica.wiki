**class Individual ():**

It defines a class that represents an individual in a genetic algorithm, assigns a random genotype, and calculates the fitness based on the performance of the genotype in approximating a target line.

1. The __init__ method initializes the attributes of the individual. It takes arguments n, g, boundslow, boundshigh, and f. If boundslow, boundshigh, or g are not provided, default values are assigned. The genotype and fitness of the individual are also set.

2. The set_random_genotype method generates a random genotype for the individual. It generates random numbers within specified bounds and stores them in a list.

3. The assign_fitness method calculates the fitness of the individual. It uses the individual's genotype to create a line without noise, represented by the equation y_ind = self.genotype[0]*x + self.genotype[1]. It then calculates the fitness by comparing the generated line (y_ind) to a target line (y), measuring the sum of squared differences (suma). The fitness is calculated as the inverse of the mean squared error (E) and assigned to the individual's fitness attribute.