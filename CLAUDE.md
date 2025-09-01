# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build System and Common Commands

### Building OpenFHE

```bash
# Standard build
mkdir build
cd build
cmake ..
make -j$(nproc)

# Debug build
cmake -DCMAKE_BUILD_TYPE=Debug ..

# Release build with optimizations
cmake -DCMAKE_BUILD_TYPE=Release -DWITH_NATIVEOPT=ON ..

# Build with specific backends
cmake -DWITH_BE2=ON -DWITH_BE4=ON ..  # Enable additional math backends

# Install (installs to build/install by default)
make install
```

### Running Tests

```bash
# Run all tests
make testall

# Run specific test suites (from build directory)
./unittest/pke_tests      # PKE scheme tests
./unittest/binfhe_tests   # Binary FHE tests  
./unittest/core_tests     # Core library tests

# Run with specific test filter
./unittest/pke_tests --gtest_filter="UTCKKS*"  # Run only CKKS tests
```

### Running Examples

```bash
# Examples are built in build/bin/examples/
./bin/examples/pke/simple-integers          # BFV integer arithmetic
./bin/examples/pke/simple-real-numbers      # CKKS real number arithmetic
./bin/examples/binfhe/boolean               # Boolean circuit evaluation
```

## Code Architecture

### Three-Layer Architecture

OpenFHE follows a three-layer architecture:

1. **CORE** (`src/core/`)
   - Math operations and lattice cryptography primitives
   - Serialization infrastructure
   - Low-level cryptographic operations
   - Key components: lattice operations, math backends, encoding schemes

2. **PKE** (`src/pke/`) - Public Key Encryption schemes for arithmetic
   - BGV scheme: Integer arithmetic with noise growth control
   - BFV scheme: Integer arithmetic with modulus switching
   - CKKS scheme: Approximate arithmetic on real/complex numbers
   - Includes bootstrapping, scheme switching, threshold FHE
   - Main entry point: `CryptoContext` class

3. **BINFHE** (`src/binfhe/`) - Binary FHE for Boolean circuits
   - FHEW/TFHE implementations (DM, CGGI schemes)
   - Boolean gate evaluation and arbitrary function evaluation
   - Optimized for Boolean circuits and lookup tables
   - Main entry point: `BinFHEContext` class

### Key Design Patterns

- **CryptoContext**: Central object managing FHE operations for PKE schemes
- **BinFHEContext**: Central object for binary FHE operations
- **Scheme-specific parameters**: Each scheme has its own parameter class (e.g., `CCParams<CryptoContextCKKS>`)
- **Encoding types**: PlaintextModulus, CoefficientPacked, Packed for different use cases

## Important Implementation Details

### Math Backends
- Default backend (BE2): Standard 64-bit or 128-bit arithmetic
- BE4: High-performance backend with optimizations
- BE6: NTL-based backend (requires WITH_NTL=ON)

### Noise Management
- BGV: Manages noise through modulus switching
- BFV: Uses RNS for efficiency
- CKKS: Rescaling after multiplication to control noise
- Bootstrapping available for CKKS to refresh ciphertexts

### Serialization
- Support for both binary and JSON serialization
- Separate serialization for keys, ciphertexts, and contexts
- Examples with "-serial" suffix demonstrate serialization

## Development Workflow

### Code Formatting
```bash
# Install pre-commit hooks
pip3 install pre-commit cpplint clang-format
pre-commit install

# Manual formatting
clang-format -i src/path/to/file.cpp
```

### Adding New Features
1. Implement in appropriate layer (core/pke/binfhe)
2. Add unit tests in corresponding unittest directory
3. Create example demonstrating usage in examples directory
4. Update documentation if API changes

### Testing Guidelines
- Unit tests use Google Test framework
- Test files follow pattern: `UnitTest<Component>.cpp`
- Benchmarks in `benchmark/src/` for performance testing
- Run `make testall` before committing changes

## Common Tasks

### Creating a CryptoContext (PKE)
```cpp
CCParams<CryptoContextCKKS> parameters;
parameters.SetMultiplicativeDepth(depth);
parameters.SetScalingModSize(scale);
auto cc = GenCryptoContext(parameters);
cc->Enable(PKE);
cc->Enable(KEYSWITCH);
cc->Enable(LEVELEDSHE);
```

### Working with Binary FHE
```cpp
auto cc = BinFHEContext();
cc.GenerateBinFHEContext(STD128_OPT, GINX);
auto sk = cc.KeyGen();
cc.BTKeyGen(sk);
```

### Performance Optimization Flags
- `WITH_NATIVEOPT=ON`: Machine-specific optimizations
- `WITH_TCM=ON`: Use tcmalloc for better memory performance
- `CMAKE_BUILD_TYPE=Release`: Release build optimizations