## Table of Contents
The structure of this document is as follows:
1. Quickstart Code Example
2. Description of Trilliasm language constructs and their semantics
3. Gluer rationale/behavior

## Quickstart Example
To get started quickly with Trilliasm, it's easiest to take a look at the documented code example below.

```c
// A Trilliasm kernel definition must reside within a C function with any signature.
void my_kernel(int mask) {
  // use preprocessing directives (SCALAR_CORE / VECTOR_CORE) to mark scalar/vector code
  // you probably want to start the function in scalar mode
  #ifdef SCALAR_CORE
  
  // --- Initial Core Configuration --- 
  // the start of scalar code requires a call to VECTOR_EPOCH, 
  // in order to disable vector core I-caches,  
  // thereby turning them into actual vector cores
  // NOTE: See Phil for info on how to construct `mask`
  VECTOR_EPOCH(mask);

  // --- Implement Kernel Code ---

  // Performing a vissue is as simple as:
  // a. call `ISSUE_VINST` on a fresh label
  // b. add the label to the end of the code (with the rest of the VISSUE KEYS below)
  // c. add a fresh "glue_point" within this label, denoting the "name" of the block contained in the label
  // d. after (or before, it doesn't matter) the call to `ISSUE_VINST`, add the demarcated vissue block,
  //    using the same name as the fresh `glue_point`
  //    (using trilliasm delimiters such as `until_next`; see below for more on trilliasm delimiters)
  // NOTE: it's only necessary to define a vissue block once; subsequent `ISSUE_VINST` calls can simply reuse the label
  ISSUE_VINST(init_label);
  #elif defined VECTOR_CORE
  asm("trillium vissue_delim until_next init");
  vector_val = 0;
  #endif

  #ifdef SCALAR_CORE
  // Recall that different prefetching strategies can segment loops into different phases
  // (e.g., warm-up, steady-state, cool-down)
  // for example:
 
  // warm-up
  for(...) {
    PREFETCH(...);
    ...
  }

  // steady-state
  // if your prefetching strategy contains the warm-up/steady-state/cool-down phases, 
  // then I recommend you define vector blocks here, in the steady state phase
  for(...)
  #elif defined VECTOR_CORE
  volatile bh;
  while(bh) // whenever code is vissued inside a `for` loop, 
            // the containing loop must be "reflected" as a while loop 
            // with a corresponding "blackhole condition" (here: `bh`)
  #endif
  { // NOTE: I've placed the open/close brackets outside any #defined directive.
    // this means it belongs in both scalar and vector code. In general, you need to ensure
    // that the intermingling of #ifdef directives generates syntactically valid C code 
    // when exactly one of SCALAR_CORE and VECTOR_CORE is defined.
    
    // perform kernel compute in vector-simd style
    #ifdef SCALAR_CORE
    VISSUE_INST(vector_iter_label);
    #elif defined VECTOR_CORE
    asm("trillium vissue_delim until_next vector_iter");
    vector_value += 1;
    #endif

    // then prefetch
    #ifdef SCALAR_CORE
    PREFETCH(...)
    ...
    #endif
  }

  #ifdef SCALAR_CORE
  // cool-down
  for(...) {
    // perform kernel compute in vector-simd style
    // NOTE: no need to redefine the `vector_iter` vissue block
    VISSUE_INST(vector_iter_label);
    ...
  }

  // --- Ending the Kernel ---
  // for TL;DR on how to end scalar/vector kernel code, simply follow this template
  // for an explanation, see the relevant section of the docs below
  // 
  // vissue the vector return vissue block
  ISSUE_VINST(vector_return_label);
  // reset vector core configurations
  DEVEC(devec_0); 
  // wait for other cores to finish
  asm volatile("fence");
  // mark scalar stack cleanup assembly (used by gluer to move return assembly to before DEVEC)
  asm("trillium vissue_delim return scalar_return"); 
  return;
  
  // VISSUE KEYS:
  // labels pointing to vector blocks
  init_label:
    asm("trillium glue_point init");
  vector_iter_label:
    asm("trillium glue_point vector_iter");
  vector_return_label:
    asm("trillium glue_point vector_return);
  
  #elif defined VECTOR
  
  // mark vector stack cleanup assembly
  asm("trillium vissue_delim return vector_return");
  return;
}
```
## Trilliasm Language Features
* Use `#define SCALAR/VECTOR_CORE` directives to separate vector and scalar code
* Mark Vissue Blocks with Trilliasm **Delimiters** and **Gluepoints**
  
  Contiguous statements can be named and grouped into a vissue-able (vissue) block by means of Trilliasm Delimiters.
  There are 3 kinds of delimiters:
    * `until_next`: groups all statements following the delimiter until the next delimiter (of any kind) is found.
    * `begin`/`end`: groups all statements after `begin` and before `end` delimiters.
      * all code blocks after an `end` delimiter and before any other delimiter are assigned a vissue key of the form `trillium_junkn` (e.g., `trillium_junk0`, `trillium_junk1`.., etc, in order of appearance).
      * these code blocks are vissue-able just like any other code block.
    * `return`: a special delimiters that MUST be placed before both the scalar and vector return statements.

  Delimiter syntax: `asm("trillium vissue_delim /*delim-kind*/ /*vissue block name*/")`

  For each vissue block, there must be a corresponding `glue_point` within the "vissue label" (i.e., the argument to `ISSUE_VINST`) of the same name.

  Some notes on delimiters:
    * the semantics of the first delimiter is slightly different: it incorporates not only the assembly corresponding to the contained vissue block, but also any "setup" assembly code that might be generated before it.
    * The `return` delimiter marks the assembly code corresponding to the `return` C statement, excluding the jump to the return address. This corresponds to "stack cleanup" code, and must be executed right before DEVEC.
    * As of this first version of Trilliasm, only the vector vissue block must be called explicitly before DEVEC. The scalar `return` delimiter must never be explicitly vissued, since the gluer will implicitly call it for you right before the DEVEC. (and after the vector `return` block, though the order doesn't matter).
    * Although the same vissue block name can be used, the last defined one of that name will override all of them. To avoid confusion, define vissue blocks exactly once, in the most natural place (e.g., the steady-state loop in the [three phase prefetch loop](http://adriansampson.net/notes/36116qn9y3sg/)).