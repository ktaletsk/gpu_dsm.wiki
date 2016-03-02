Implementation of multiple tau correlator described in "Efficient on the fly calculation of time correlation functions in computer simulations" (http://dx.doi.org/10.1063/1.3491098) in CUDA.

We start with creating class c_correlator, containing all necessary variables for storing and calculating multiple tau correlator. All variables are device (GPU) variables, though they need to be initialized in host (CPU) code (see class constructor)

... documentation writing in progress