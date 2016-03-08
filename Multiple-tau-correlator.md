Implementation of multiple-tau correlator described in paper "Efficient on the fly calculation of time correlation functions in computer simulations" (http://dx.doi.org/10.1063/1.3491098) in CUDA.

We start with defining class **c_correlator**, containing all necessary variables for storing and calculating multiple tau correlator. All device (GPU) variables are grouped in structure , though they need to be initialized in host (CPU) code (see class constructor)

Multiple-tau correlator consist of s+1 levels of size p with timestep increasing m times between levels. Parameters m and p are defined staticly as `correlator_size` and `correlator_res`. 

Each level contains 3 arrays of size p (notaion from paper):
- D<sub>ij</sub> to store the data
- C<sub>ij</sub> to store the correlation results
- N<sub>ij</sub> is a counter used to calculate averages

Each level contains an accumulator A<sub>i</sub> and counter M<sub>i</sub> 

Therefore, for _every chain_ we have:
- arrays of size p&times;s: D<sub>ij</sub>, C<sub>ij</sub>, N<sub>ij</sub>
- arrays of size s: A<sub>i</sub>, M<sub>i</sub>

c_correlator object is a member of structure ensemble_call_block, storing information about big block of chains (up to 20000 of them). Therefore, all correlator objects will have additional dimension of chain index (1...nc). Finally, our arrays are:
- arrays of size p&times;s&times;nc: D<sub>ijn</sub> (`cudaArray* d_shift`), C<sub>ijn</sub> (`cudaArray* d_correlation`), N<sub>ijn</sub> (`cudaArray* d_ncorrelation`)
- arrays of size s&times;nc: A<sub>in</sub> (`float4* accumulator`) , M<sub>in</sub> (`int* counter`)

Due to the [limitations of 3D cudaArray's](https://www.cs.cmu.edu/afs/cs/academic/class/15668-s11/www/cuda-doc/html/group__CUDART__MEMORY_g4a8473bad5109b6cf1794b4154cc3e0d.html#g4a8473bad5109b6cf1794b4154cc3e0d) we need to flatten them in i+j: D<sub>xn</sub>=D<sub>(i*p+j)n</sub>

We initialize them in the following way:

    unsigned int isize = correlator_size*nc;
    unsigned int widthsize = correlator_size*numcorrelators;
    unsigned int f4bytes = isize * sizeof(float4);

    cudaMallocArray(&d_shift, &channelDesc4, widthsize, nc, cudaArraySurfaceLoadStore);
    cudaMallocArray(&d_correlation, &channelDesc4, widthsize, nc, cudaArraySurfaceLoadStore);
    cudaMallocArray(&d_ncorrelation, &channelDesc4, widthsize, nc, cudaArraySurfaceLoadStore);
    cudaMalloc((float4**)&accumulator, f4bytes);
    cudaMalloc((int4**)&counter, f4bytes);


_... documentation writing is in progress_