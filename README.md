# vBOIDs Artifact Description

This artifact supports the evaluation of **vBOIDs**, a container scheduling system that introduces a coarse-grained BOID abstraction and a two-level balancing mechanism to reduce scheduling chaos in high-density containerized microservices.

The artifact provides a preconfigured remote testbed and scripts for reproducing the key evaluation figures from the paper. In particular, it allows reviewers to reproduce the main end-to-end throughput, latency, and CPU-migration trends for the Hotel Reservation, Social Network, Media Microservices, Google Online Boutique, and scalability experiments.

Due to current authorization restrictions from AFRL, we are not able to release the vBOIDs source code at this time. Instead, the artifact provides access to a preconfigured machine with the prototype kernel and benchmark environment already installed. The artifact is intended to support reproducibility of the paper’s main experimental claims, rather than source-level inspection or modification of the vBOIDs implementation.

## Artifact Scope

This artifact is designed to reproduce the following claims:

1. vBOIDs improves end-to-end performance for containerized microservices that suffer from excessive scheduler-induced migrations. Figs. (2,3, 15).
2. vBOIDs substantially reduces inter-core CPU migrations compared with default container scheduling. Figs. (4, 9, 12), Tables (1, 3).
3. vBOIDs achieves performance close to manually pinned containers while avoiding static pinning. Figs. (2, 4, 7, 10).
4. vBOIDs preserves scalability under high container density. (Fig. 17).

The artifact does not currently support rebuilding the vBOIDs kernel from source, since the prototype source code is not released with this submission.

## Testbed Access

Reviewers can access the preconfigured testbed using SSH:

```bash
ssh -p 12345 root@kaesi.dev
````

The password is provided through HotCRP. Only one reviewer should use the testbed at a time, since the experiments require exclusive access to the machine to avoid interference.

## Testbed Configuration

The artifact is configured on the same class of machine used for the paper’s evaluation:

* Two-socket Intel Xeon Gold 6430 server
* 64 physical cores total, with hyperthreading disabled
* Ubuntu 22.04
* Modified Linux 6.15.0 kernel with vBOIDs support
* Docker for container experiments
* Firecracker for micro-VM baselines

All benchmark dependencies, scripts, workloads, and plotting tools are already installed under:

```bash
/src/artifact
```

## Reproducing All Results

To reproduce all supported artifact results, run:

```bash
cd /src/artifact
./scripts/run_ae.sh
```

This run takes approximately **35–45 hours**.  Due to this, we recommend running the script and then checking back later to view the results. The generated figures and tables will be written to:

```bash
/src/artifact/out/
```

After running the experiments, please run our cleanup script.  This will delete the generated outputs and leave the machine ready for the next reviewer.  You are encouraged to make a copy of the `/src/artifact/out` directory first:

```
cp -ap /src/artifact/out /root/output.reviewerX
/src/artifact/scripts/cleanup.sh
```

Because the experiments are performance-sensitive, reviewers should avoid running other workloads on the testbed during the evaluation.

## Reproducing Individual Experiments

Each benchmark can also be run independently. 

### Hotel Reservation (10-12 hrs)

Run:

```bash
cd /src/artifact
./scripts/ae/hotel_reservation.sh
```

Expected outputs:

```bash
/src/artifact/out/fig2.pdf
/src/artifact/out/fig3.pdf
/src/artifact/out/fig4.pdf
/src/artifact/out/table1.tex
```

This experiment reproduces the Hotel Reservation results from Figures 2–4 and Table 1.

Expected trends:

* Container Default reaches its SLO limit around 1000 RPS.
* Container Pinned, Firecracker, and vBOIDs sustain higher load.
* vBOIDs significantly reduces CPU migrations compared with Container Default.
* Table 1 shows that vBOIDs reduces inter-core migrations relative to default container scheduling.

### Social Network (10-12 hrs)

Run:

```bash
cd /src/artifact
./scripts/ae/social_network.sh
```

Expected outputs:

```bash
/src/artifact/out/fig7.pdf
/src/artifact/out/fig8.pdf
/src/artifact/out/fig9.pdf
/src/artifact/out/table3a.hex
```

This experiment reproduces the Social Network results from Figures 7–9 and the Social Network portion of Table 3.

Expected trends:

* Container Pinned and vBOIDs sustain high request rates without violating the latency SLO.
* vBOIDs reduces CPU migrations substantially compared with default container scheduling.
* vBOIDs achieves performance close to the pinned-container baseline without requiring manual thread pinning.

### Media Microservices (6-10 hrs)

Run:

```bash
cd /src/artifact
./scripts/ae/media_microservices.sh
```

Expected outputs:

```bash
/src/artifact/out/fig10.pdf
/src/artifact/out/fig11.pdf
/src/artifact/out/fig12.pdf
/src/artifact/out/table3b.tex
```

This experiment reproduces the Media Microservices results from Figures 10–12 and the Media Microservices portion of Table 3.

Expected trends:

* vBOIDs reaches a higher load than Container Default before violating the SLO.
* vBOIDs lowers CPU migrations compared with default container scheduling.

### Google Online Boutique (~30min)

Run:

```bash
cd /src/artifact
./scripts/ae/boutique.sh
```

Expected output:

```bash
/src/artifact/out/fig15.pdf
```

This experiment reproduces the Google Online Boutique result from Figure 15.

Expected trends:

* vBOIDs sustains higher load than Container Default.
* vBOIDs maintains lower average and tail latency than Container Default at higher loads.

### Scalability (10-12 hrs)

Run:

```bash
cd /src/artifact
./scripts/ae/scalability.sh
```

Expected output:

```bash
/src/artifact/out/fig17.pdf
```

This experiment reproduces the scalability result from Figure 17.

Expected trend:

* vBOIDs supports a significantly larger number of background containers than Container Default before performance degrades.

## Output Files

All generated figures and tables are written to:

```bash
/src/artifact/out/
```

The most important outputs are:

```bash
fig2.pdf      # Hotel Reservation throughput
fig3.pdf      # Hotel Reservation latency
fig4.pdf      # Hotel Reservation CPU migrations
table1.md     # Hotel Reservation statistics

fig7.pdf      # Social Network throughput
fig8.pdf      # Social Network latency
fig9.pdf      # Social Network CPU migrations
table3a.md    # Social Network statistics

fig10.pdf     # Media Microservices throughput
fig11.pdf     # Media Microservices latency
fig12.pdf     # Media Microservices CPU migrations
table3b.md    # Media Microservices statistics

fig15.pdf     # Google Online Boutique results
fig17.pdf     # Scalability results
```

## Notes on Reproducibility

The exact numerical values may vary slightly across runs due to normal performance variability in long-running microservice experiments. The expected outcome is that the generated figures reproduce the qualitative trends reported in the paper: vBOIDs reduces CPU migrations, improves latency stability, and sustains higher load than default container scheduling for workloads affected by scheduling chaos.

If an experiment fails or produces incomplete output, reviewers should check that no other user is currently running experiments on the testbed and then rerun the corresponding benchmark script.
