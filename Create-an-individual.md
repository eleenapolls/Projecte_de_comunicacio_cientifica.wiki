class individual():
    def __init__(self, n=1, g=None, boundslow=None, boundshigh=None, f=0): # Definim els atributs corresponents
        self.n = n
        self.boundslow = np.array(boundslow) 
        self.boundshigh = np.array(boundshigh)
        self.genotype = np.array(g)
        self.fitness = f
        
        if self.boundslow is None:
            self.boundslow = np.zeros(self.n)
            
        if self.boundshigh is None:
            self.boundshigh= np.ones(self.n)
            
        if self.genotype is None: # Si no es defineix el genotip, li assignem la funció set_random_genotype
            self.genotype = self.set_random_genotype()
        
    def set_random_genotype(self):
        random_gen = [] # Creem llista 
        
        for i in range (self.n):
            w = np.random.uniform (self.boundslow[i],self.boundshigh[i]) #generem nombre aleatori en un rang específic
            random_gen.append(w) # Afegim el número a la llista
        return random_gen 
    
    def assign_fitness (self):
        x = np.arange(1,11)
        y_ind = self.genotype[0]*x + self.genotype[1] #Recta sense soroll
        
        a0 = 2
        b0 = -2
        y = a0*x + b0
        diferencia = y_ind - y
        suma = sum((diferencia)**2)
        n = len(x)
        E = (1/n)*suma
        self.fitness = 1/E


It defines a class that represents an individual in a genetic algorithm, assigns a random genotype, and calculates the fitness based on the performance of the genotype in approximating a target line.
1. The __init__ method initializes the attributes of the individual. It takes arguments n, g, boundslow, boundshigh, and f. If boundslow, boundshigh, or g are not provided, default values are assigned. The genotype and fitness of the individual are also set.

2. The set_random_genotype method generates a random genotype for the individual. It generates random numbers within specified bounds and stores them in a list.

3. The assign_fitness method calculates the fitness of the individual. It uses the individual's genotype to create a line without noise, represented by the equation y_ind = self.genotype[0]*x + self.genotype[1]. It then calculates the fitness by comparing the generated line (y_ind) to a target line (y), measuring the sum of squared differences (suma). The fitness is calculated as the inverse of the mean squared error (E) and assigned to the individual's fitness attribute.