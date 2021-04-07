Bottlenecks per bench.

Gemm/2mm/3mm
  - Scalar core too much work, terrible vector core util. Would like to do longlines, but not obviously mappable.

Fdtd2d
  - Router stalls and frame stalls --> trying to increase fetch width 8->16

Gesummv
  - Frame stalls --> try to increase fetch width 8->16

Conv2d
  - Scalar core too much work. Longlines mostly resolves this. But still seems like the main bottleneck

syrk/syr2k
  - Not a ton of stalls, but pretty sensitive to network width. Not sure why SIMD throughput irrelevant (+12% perf) on this one.




  