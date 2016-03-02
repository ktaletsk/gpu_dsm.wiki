Implementation of multiple tau correlator described in paper "Efficient on the fly calculation of time correlation functions in computer simulations" (http://dx.doi.org/10.1063/1.3491098) in CUDA.

We start with creating class c_correlator, containing all necessary variables for storing and calculating multiple tau correlator. All variables are device (GPU) variables, though they need to be initialized in host (CPU) code (see class constructor)

Parameters m and p (notation from paper) are defined staticly as **correlator_size** and **correlator_res**
Each level contains 3 arrays of size p:
- Dij to store the data (**cudaArray* d_shift**)
- Cij to store the correlation results (**cudaArray* d_correlation**)
- Nij is a counter used to calculate averages (**cudaArray* d_ncorrelation**)
Each level contains an accumulator Ai (**float4* accumulator**) and counter Mi (**int* counter**)

... documentation writing in progress