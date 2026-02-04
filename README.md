 
# Term2Inv

Term2Inv is a tool for **nonlinear loop invariant inference** using **large language models (LLMs)**. It is built upon the open-source projects **c-convertor** and **Clause2Inv**, and is packaged in the **SV-COMP's** experimental setup for evaluation.



## Preparation

For easier reproduction, the paper’s experimental environment is already configured in a **virtual machine** and uploaded to **[Zenodo](https://zenodo.org/records/18477610)**. Please first download and launch the VM image from Zenodo, then follow the steps below inside the VM.

---

## Running Term2Inv

### Run on Benchmarks (BenchExec)

From the repository root, enter the following command in the command line (the commands to run other tools are similar):

```bash
$ cd ./TermInv-Expr
$ ./scripts/execute_runs/execute-runcollection.sh     \
  scripts/execute_runs/../../benchexec/bin/benchexec \
  scripts/execute_runs/../../archives/Term2inv.zip \
  scripts/execute_runs/../../benchmark-defs/term2inv-5-mini-verify.xml  \
  "witness.graphml witness.yml" \
  scripts/execute_runs/../../results-verified/ \
  --container --memorylimit 15GB --limitCores 4 -N 1 --timelimit 900  \
  --network-access --keep-system-config --read-only-dir / \
  --overlay-dir ./ --hidden-dir /home/
````

**Notes**

* `term2inv-5-mini-verify.xml` describes which benchmarks to validate.
* Tool execution parameters are configured in:`./Term2Inv-Expr/benchexec/benchexec/tools/term2inv-5-mini-verify.py`

### Results

Results are saved to:`./Term2Inv-Expr/results-verified`. You can generate an HTML report using `table-generator`:

```bash
$ ./Term2Inv-Expr/benchexec/bin/table-generator ./Term2Inv-Expr/record/inv/term2inv-5-mini.2026-xx-xx_xx-xx-xx.results.SV-COMP25_unreach-call.ReachSafety-Loops.xml.bz2
```

This will produce a browsable HTML summary of the run.  Since the environment is built directly on top of the **SV-COMP competition scripts**, you can refer to the [SV-COMP competition scripts documentation](https://gitlab.com/sosy-lab/benchmarking/competition-scripts/#instructions-for-execution-and-reproduction) for more details on execution and reproduction:

---

### Run on Single Benchmark

To run Term2Inv on a single benchmark and print results directly to the terminal:

```bash
$  cd ./TermInv-Expr/archives/Term2inv
$  bin/term2inv <c file> <model>
```

Example:

```bash
$ bin/term2inv ../../sv-benchmarks/c/nla-inv/NL18.c gpt-5-mini
```

---

## Acknowledgements

This artifact builds upon the following projects:

* [c_convertor](https://github.com/psy054duck/c_convertor)
* [Clause2Inv](https://github.com/SoftWiser-group/Clause2Inv)
* SV-COMP ([BenchExec](https://github.com/sosy-lab/benchexec) && [competition scripts](https://gitlab.com/sosy-lab/benchmarking/competition-scripts/#instructions-for-execution-and-reproduction))

---

 