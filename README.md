
## Overview

TRust<sup>2</sup> is an open project to develop formally Verified toolchain for the Rust language using theorem provers such as [Isabelle/HOL](https://isabelle.in.tum.de/), [Lean](https://lean-lang.org/), and [Rocq](https://rocq-prover.org/). The toolchain will include formal languages, program verifier, static analyzer, verified compilers, and code generator for Rust. 

<p align="center">
<img src="overview.png" alt="TRust" width="800px"/>
</p>

### Model-Based Development
[AADL](https://www.sae.org/standards/as5506b-architecture-analysis-design-language-aadl) and [SysML](https://sysml.org/) are widely used in safety-critical domains such as aerospace and automotive. We are exploring the generation of executable Rust code from these high-level models.

- AADL-to-Rust
- SysMLv2-to-Rust

### Theorem Provers

Theorem provers (TPs), including Isabelle/HOL, Lean, and Rocq, are employed to guarantee expected properties of given programs. We are working on bidirectional code generation between these TPs and Rust.

- Isabelle2Rust
- Rust2Isabelle (e.g., based on the [Aeneas-Charon project](https://aeneasverif.github.io/))

### Rust Contract Specification
We are developing a formal specification following the design-by-contract principle for Rust. Existing efforts in Rust include [Verus](https://github.com/verus-lang/verus), [Prusti](https://github.com/viperproject/prusti-dev), and others. Our current toolchain and specification language are still work in progress.

### Real-world Rust Applications

- [Solana blockchain](https://github.com/solana-labs/solana)
- [Hvisor](https://github.com/syswonder/hvisor)

## Publications 

### Overview of TRust<sup>2</sup> 
- *[TRust2: Towards Formally Verified Toolchain of Rust Language in Isabelle/HOLs](https://link.springer.com/content/pdf/bfm:978-981-95-4213-0/1)*, by Yongwang Zhao. Keynote/Invited Paper, 26th International Conference on Formal Engineering Methods (ICFEM 2025) , Hangzhou, China, November 10–13, 2025

### 2026

- *[A Principled Compilation Framework for Translating AADL-Light Software Architectures to Rust](https://shenghaoyuan.github.io/publications.html#jsa-2026)*, by Jian Cheng, Zhibin Yang, Shenghao Yuan, Yuxuan Hou, Hao Liu, and Jean-Pierre Talpin. Journal of Systems Architecture, accepted, to appear. [Code](https://github.com/OpenSourceVerif/AADL2Rust/tree/paper-final).

- *[Formal Verification of a Memory Allocator for Rust Hypervisors: From Verified to Deployable Code with Functional Equivalence Guarantees](https://github.com/shenghaoyuan/shenghaoyuan.github.io/blob/master/publications/2026-OOPSLA.pdf)*, by Liu Jun, Liu Jingxuan, Shenghao Yuan, David Sanan, Chen Kang, Cao Donggang and Yongwang Zhao. Formal Methods in Computer-Aided Design 2026(FMCAD26), to appear.

- *[Formalizing the Linux eBPF Core ISA: A Mechanized Operational Semantics and Its Real-World Applications](https://github.com/shenghaoyuan/shenghaoyuan.github.io/blob/master/publications/2026-OOPSLA.pdf)*, by Shenghao Yuan, Yazhou Tang, Tianci Cao, Frédéric Besson, Jean-Pierre Talpin, Mingshuai Chen. OOPSLA26, to appear.

- *[A RISC-V JIT Backend for Solana eBPF: Enabling Multi-Architecture Deployment of Blockchain Virtual Machines](https://bcra-conf.seedsbit.com/program)*, by Jun Liu, Jiayi Lu, Shenghao Yuan, David Sanan, Yongwang Zhao. International Conference on Blockchain Research and Applications (BCRA 2026) (published in the Journal of Blockchain: Research and Applications).


### 2025

- *[A complete formal semantics of eBPF instruction set architecture for Solana](https://dl.acm.org/doi/10.1145/3720414)*, by Shenghao Yuan, Zhuoruo Zhang, Jiayi Lu, David Sanan, Rui Chang, Yongwang Zhao. OOPSLA25, Singapore, ACM Program. Lang. 9, OOPSLA1, Article 80 (April 2025), 27 pages.

- *[Tacco: A Framework for Ensuring the Security of Real-World TEEs via Formal Verification](https://ieeexplore.ieee.org/document/11106232)*, by Jilin Hu, Yongwang Zhao, Shuangquan Pan, Zuohua Ding, and Kui Ren. IEEE Transactions on Dependable and Secure Computing (TDSC), VOL. 22, NO. 6, NOVEMBER/DECEMBER 2025, pp. 6983 - 6997.

- *[Formalizing x86-64 ISA in Isabelle/HOL: A Binary Semantics for eBPF JIT Correctness](https://link.springer.com/chapter/10.1007/978-981-96-0602-3_11)*, by Jiayi Lu, Shenghao Yuan, David Sanan, Yongwang Zhao. 10th Symposium on Dependable Software Engineering: Theories, Tools and Applications (SETTA 2024), Hong Kong, China, November 26–28, 2024, pp. 197-216.

- *[面向Rust语言的形式化验证方法研究综述](https://www.jos.org.cn/jos/article/abstract/7353)*, 张卓若,常瑞,杨申毅,陈芳. 软件学报,2025,36(8):0. 

## Current Members (Alphabetical)

[Jian Cheng](https://github.com/chengjian646), [Zefeng Cheng](https://github.com/X-Bulow), [Hao Liu](https://github.com/Liuhao0917), [Jun Liu](https://github.com/LiuJun5817), [Jiayi Lu](https://lujiayi1008.github.io/), Di Luo, [David Sanan](https://davidsanan.github.io/), [Keshen Xiang](https://github.com/sssxks), [Zhibin Yang](https://faculty.nuaa.edu.cn/yangzhibin/zh_CN/index.htm), [Shenghao Yuan](https://shenghaoyuan.github.io/), [Qiyuan Xu](https://qiyuan.me/), [Yuhan Zou](https://github.com/temp66), [Jiarui Zhao](https://github.com/AphrixZjr), [Yongwang Zhao](https://lvpgroup.github.io/)

## alumni (Alphabetical)
[Rui Chang](https://person.zju.edu.cn/changrui), Shenyi Yang, [Zhuoruo Zhang](https://github.com/zhuoruo)

## Source Code

Following the MIT license, the source code of TRust<sup>2</sup> is available at https://github.com/OpenSourceVerif 

_Note: some projects within TRust<sup>2</sup> are initially developed in private repositories. They will be made publicly available once the corresponding submissions or declarations have been accepted/completed_

## Documentation

## Sponsors

<!-- Official logo: https://github.com/zulip/zulip/blob/main/static/images/logo/zulip-icon-circle.svg -->
<a href="https://zulip.com/">
  <img src="assets/images/zulip-icon-circle.svg" alt="Zulip" width="64" height="64">
</a>

We thank [Zulip](https://zulip.com/) for sponsoring free Zulip Cloud Standard hosting for the TRust<sup>2</sup> community.


## Links

1. [Phi-System](https://github.com/xqyww123/phi-system): an experimental certified programming language and also a generic verification platform.
1. [CertSBF](https://github.com/OpenSourceVerif/CertSBF/tree/oopsla25-ae): A complete formal semantics of eBPF instruction set architecture for Solana. 
1. [Solana-x64-Semantics](https://github.com/OpenSourceVerif/Solana-x64-Semantics): Formalizing x64 binary semantics in Isabelle/HOL. 
1. [RustLight AST](https://github.com/OpenSourceVerif/RustLightAST): A lightweight Rust subset AST crate used by all Rust code generation tasks in TRust<sup>2</sup>


<p align="center">
<a href="https://clustrmaps.com/site/1c34d" title="Visit tracker"><img src="//www.clustrmaps.com/map_v2.png?d=TTJIp2Z710NHOwDUNesA6uMqU3dX8kAJiL7b36c4rK0&cl=ffffff"></a>
</p>
