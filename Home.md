cuGMP实现了在cuda上的GMP库的整数部分，需要浮点计算的请参见 CUMP 库。

请将Makefile中的sm_和compute_ 类别更新。
GTX750，需要置为 sm_50 和 compute_50 才能运行。
默认的sm_20只能适应更弱的显卡。