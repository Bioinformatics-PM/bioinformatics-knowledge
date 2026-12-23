---
aliases:
  - Cloud
  - IaaS
  - Infrastructure as a Service
  - Object Storage
  - Data Egress
  - Informatique en nuage
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Secure Shell]]"
  - "[[File System]]"
  - "[[Container]]"
  - "[[High-Performance Computing]]"
related:
  - "[[Job Scheduler]]"
  - "[[Cloud Workflow Execution]]"
  - "[[Workflow Management System]]"
  - "[[Data Repository]]"
  - "[[Controlled-Access Data]]"
  - "[[FASTQ Format]]"
  - "[[Parallel Computing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Mell 2011 - The NIST Definition of Cloud Computing]]"
  - "[[Langmead 2018 - Cloud Computing for Genomic Data Analysis and Collaboration]]"
  - "[[Katz 2022 - The Sequence Read Archive - A Decade More of Explosive Growth]]"
  - "[[Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Cloud Computing

> [!abstract]
> Cloud computing rents machines, storage and network transfer on demand and bills them by use, so a bioinformatician can start a thousand cores for an afternoon, or analyze public sequencing data where they already sit, provided the bill (compute, storage and data leaving the cloud) is estimated before it arrives.

## Definition

NIST defines **cloud computing** as a model for on-demand network access to a shared pool of configurable computing resources (networks, servers, storage, applications, services) that can be provisioned and released rapidly with minimal management effort. Its five essential characteristics are on-demand self-service, broad network access, resource pooling, rapid elasticity and **measured service**: usage of storage, processing and bandwidth is metered, monitored and reported.[^nist] For genomics, it means renting computers, storage and bandwidth on a pay-for-what-you-use basis.[^langmead]

## Why it matters

- **Public data already live there.** NCBI replicated the Sequence Read Archive on Google Cloud and Amazon Web Services, with metadata queryable in SQL; computing next to those copies avoids downloading terabytes ([[Data Repository]]).[^katz]
- **Elastic capacity.** No queue and no fixed cluster size: rent 200 machines for two hours instead of waiting for a shared cluster ([[High-Performance Computing]]).[^nist]
- **Costs are real money.** Every hour, gigabyte-month and gigabyte transferred is billed; an analysis must be costed like an experiment, and the data transfer line is the one that surprises.[^nist]
- **Portability.** Containers and workflow definitions run the same on a laptop, a cluster or a cloud machine ([[Container]]),[^kurtzer] which is how [[10-genomic-pipeline]] can target either, and the subject of [[Cloud Workflow Execution]] (M1).

## Core (L2)

### Service and deployment models

NIST distinguishes three **service models** by how much the provider manages, and four **deployment models** by who shares the infrastructure (private, community, public, hybrid).[^nist]

| Model | You get | You manage | Bioinformatics example |
|---|---|---|---|
| Infrastructure as a Service (IaaS) | virtual machines, storage, networks | operating system, tools, data | a VM where you run your [[Container]] images |
| Platform as a Service (PaaS) | a managed platform to run your code | your code and its inputs | a managed batch or workflow service that runs your jobs |
| Software as a Service (SaaS) | a finished application | your data and settings | a hosted analysis web application |

In IaaS, the consumer provisions processing, storage and networks and can run arbitrary software, including operating systems.[^nist] Most bioinformatics starts there.

### The three things you rent

1. **Compute.** A virtual machine (instance) with a number of virtual CPUs and an amount of memory, billed for the time it exists, whether it computes or idles. You reach it with [[Secure Shell]] and stop it when the work is done.
2. **Storage.** Billed per gigabyte per month, separately from compute, and it keeps billing when no machine runs. Cloud data usually sit in **object storage**: files ("objects") in a bucket, addressed by URLs such as `s3://bucket/path/file.fq.gz` or `gs://bucket/path/file.fq.gz`, copied to and from a machine's local disk by command-line clients rather than edited in place.
3. **Network transfer.** Bandwidth is a metered resource:[^nist] data leaving the provider's network (**egress**) to your laptop or cluster is billed per gigabyte. Whether inbound transfer or transfer between regions is billed is a line of the provider's price list to check, not to assume.

The metering is what makes the bill predictable: cost is a sum of quantities times unit prices (Mathematical representation).

### Compute next to the data

```mermaid
flowchart LR
    A["Public archive copy<br/>(cloud object storage)"] -- "same region:<br/>copy to VM" --> V["VMs or batch jobs<br/>(containers)"]
    V -- "small results<br/>(VCF, tables): egress" --> U["laptop or cluster"]
    A -. "download everything:<br/>large egress" .-> C["your cluster"]
```

When inputs are large and results small (reads in, variant calls out), moving the computation to the data transfers only the results. NCBI's SRA copies on two clouds, metadata searchable with BigQuery and Athena, and normalized "SRA original" files freely accessible through the AWS Registry of Open Data, are the case in point.[^katz] A typical session (not run here; the sandbox has no cloud account, and `<bucket>` and `<run>` stand for the locations given on the dataset's page):

```bash
# 1. find runs: SQL over the SRA metadata tables (BigQuery or Athena console)
# 2. on a VM in the same region as the data, copy one run to local disk
aws s3 cp --no-sign-request s3://<bucket>/<run>/<run> ./
# 3. run the pipeline step in its container, write results locally
apptainer exec samtools.sif samtools ...
# 4. copy results to your own bucket, or download the small files
aws s3 cp results/ s3://<my-bucket>/results/ --recursive
# 5. delete the VM (and temporary buckets) when done
```

`--no-sign-request` reads a public bucket without credentials. Each step that runs in the cloud is billed by the clock, which rewards scripts that stop the machine when they finish.

### A cost estimate before the first command

Prices change and differ between providers and regions, so the estimator below takes them as parameters, expressed in units of the egress price of one gigabyte ($p_e = 1$). With real prices from the provider's page, the same code gives an estimate in currency. The project (invented): 100 samples of 50 GB of compressed reads, 4 instance-hours each, 0.5 GB of results per sample, data kept for a week (0.25 month).

```python
# Prices are symbolic: everything is expressed in units of the egress price of 1 GB (p_egress = 1).
# Replace them with the provider's current list prices before using the numbers.


def cloud_cost(instance_hours, gb_stored, months, gb_out, p_hour, p_gb_month, p_egress=1.0):
    """Cost of an analysis run inside the cloud: compute + storage + data leaving the cloud."""
    parts = {"compute": instance_hours * p_hour,
             "storage": gb_stored * months * p_gb_month,
             "egress": gb_out * p_egress}
    parts["total"] = sum(parts.values())
    return {k: round(v, 1) for k, v in parts.items()}


def download_cost(gb_in, p_egress=1.0):
    """Cost of copying the input data out of the cloud to compute elsewhere."""
    return gb_in * p_egress


n, gb_per_sample, gb_result, hours_per_sample = 100, 50, 0.5, 4      # invented project
for ratio in (2, 8, 16):                    # instance-hour price / egress price per GB
    c = cloud_cost(instance_hours=n * hours_per_sample, gb_stored=n * (gb_per_sample + gb_result),
                   months=0.25, gb_out=n * gb_result, p_hour=ratio, p_gb_month=0.25)
    print(ratio, c, "download:", download_cost(n * gb_per_sample))

# Break-even instance-hour price: compute in the cloud is cheaper below it
storage = n * (gb_per_sample + gb_result) * 0.25 * 0.25
p_star = (download_cost(n * gb_per_sample) - n * gb_result - storage) / (n * hours_per_sample)
print("break-even p_hour / p_egress =", round(p_star, 2))
```

Output:

```text
2 {'compute': 800, 'storage': 315.6, 'egress': 50.0, 'total': 1165.6} download: 5000.0
8 {'compute': 3200, 'storage': 315.6, 'egress': 50.0, 'total': 3565.6} download: 5000.0
16 {'compute': 6400, 'storage': 315.6, 'egress': 50.0, 'total': 6765.6} download: 5000.0
break-even p_hour / p_egress = 11.59
```

The storage ratio (a GB-month at a quarter of a GB of egress) is invented too. The download option is costed as egress only, assuming your cluster's compute and storage are free to you. Read the result as a rule: with these quantities, computing in the cloud is cheaper as long as an instance-hour costs less than about 11.6 times the egress price of one gigabyte; look up the two prices and compare.

## Advanced (L3)

**Utilization decides cluster versus cloud.** A machine you own or share costs the same whether busy or idle; a rented one costs only while it exists. Rented capacity wins for bursts and for data already in the cloud; a well-used local cluster wins for steady load. Elasticity also changes the time axis: under linear billing, 400 instance-hours cost the same on 1 machine for 400 hours or on 100 machines for 4 hours, so an embarrassingly parallel batch ([[Parallel Computing]]) can finish a hundred times sooner for the same compute cost.[^nist]

**Hidden lines of the bill.** Storage that outlives the analysis (intermediate BAMs kept "for now"), idle machines left running, repeated downloads of the same reference, and transfers between regions. Tag resources by project, set budget alerts, and delete intermediates that a pipeline can regenerate.

**Controlled-access human data.** Moving data to a cloud does not change who may read them: access approvals, security requirements and data-use terms follow the data ([[Controlled-Access Data]]).

**From one VM to managed workflows.** Beyond a handful of machines, a [[Workflow Management System]] submits each step as a containerized task to a cloud batch service, stages inputs and outputs through object storage and retries failures; this is [[Cloud Workflow Execution]] (M1).

## Mathematical representation

Let a project use $H$ instance-hours at price $p_h$ per hour, store $G$ gigabytes for $t$ months at $p_s$ per GB-month, and transfer $E$ gigabytes out of the cloud at $p_e$ per GB. Under measured service the cost is linear in the quantities:

$$\text{cost} = p_h H + p_s G t + p_e E.$$

> [!tip] In plain words
> Quantity times price, three times. With invented prices: 100 hours at 0.5, 200 GB kept 3 months at 0.02, and 50 GB taken out at 0.1 cost $50 + 12 + 5 = 67$.

Elasticity: running $N$ jobs of duration $\tau$ on $k$ machines takes about $\lceil N/k \rceil \tau$ but costs $p_h N \tau$ whatever $k$ (ignoring start-up time).

**Compute here or download?** For input size $D$, result size $R$ and compute need $H$, computing in the cloud costs $p_h H + p_s G t + p_e R$, downloading costs $p_e D$ (counting only the cloud's charges). Computing in the cloud is cheaper when

$$p_h < p^* = \frac{p_e (D - R) - p_s G t}{H}.$$

> [!tip] In plain words
> The top is what is saved by taking out the small result instead of the large input, minus the storage bill. Spread over the $H$ hours of computing, it gives the highest hourly price worth paying. Above $p^*$, downloading is cheaper.

In the example, $D = 5000$, $R = 50$, $G t = 5050 \times 0.25$, $p_s = 0.25$, $H = 400$ and $p_e = 1$ give $p^* = (4950 - 315.6)/400 \approx 11.59$, the value printed above.

## Computational representation

Cost estimation is plain arithmetic over a dictionary of quantities and a dictionary of prices, as in the estimator above. Keep prices in one configuration file with their source and date, so estimates are reproducible and updated in one place. Data locations are URLs (`s3://`, `gs://`, `https://`), and a pipeline's configuration lists them like local paths ([[Workflow Management System]]).

## Worked example

> [!example] How big are the data, and what would moving them cost? (invented project)
> A study re-analyzes 100 human genomes sequenced at 30-fold coverage, read from a cloud copy.
>
> 1. **Bases per genome.** The human genome is about $3.055 \times 10^9$ bp;[^nurk] at 30-fold coverage, $3.055 \times 10^9 \times 30 \approx 9.17 \times 10^{10}$ bases.
> 2. **Uncompressed FASTQ.** Each base takes one sequence letter and one quality letter ([[FASTQ Format]]): about 183 GB per genome before compression and ignoring headers, so roughly 18 TB for 100 genomes. Compressed files are several times smaller; use the sizes listed by the archive, not this upper bound.
> 3. **Downloading.** Egress cost is linear: $E \times p_e$ with $E$ the compressed total. Time too: at a sustained 1 Gbit/s (125 MB/s), each terabyte takes $10^{12}/1.25 \times 10^{8} = 8000$ s, about 2.2 h, before any computing.
> 4. **Computing in place.** Results (variant calls) are much smaller than the reads, so $R \ll D$ and $p^*$ is large: the cloud is likely cheaper unless instance-hours are expensive relative to egress. Compute $p^*$ with real prices.
> 5. **Decision record.** Write the quantities, the prices with their date and source, and the estimate in the project's README, next to the pipeline that will run.

## Common misconceptions

> [!warning] "The cloud is cheaper" (or "more expensive")
> Neither in general: cost is $p_h H + p_s G t + p_e E$ against what the alternative costs you. Bursty work and data already in the cloud favor renting; steady load on a free or owned cluster does not.

> [!warning] "Transfers are free"
> Bandwidth is metered like processing and storage.[^nist] Downloading a large dataset can cost more than analyzing it in place.

> [!warning] "When the analysis stops, the bill stops"
> Storage bills per month whether or not a machine runs, and a running but idle instance bills by the hour. Delete what you do not need, and stop machines from the script that uses them.

> [!warning] "A bucket is a big shared disk"
> Objects are copied whole between object storage and a machine's local disk; tools that expect a POSIX file system read the local copy. Plan stage-in, compute, stage-out, and local disk large enough for one sample at a time.

## Exercises

> [!question] Exercise 1 (L2, Python)
> Compute the number of bases of a 30-fold human genome and the uncompressed size of its sequence and quality letters in FASTQ.

> [!success]- Solution
> ```python
> genome_bp, depth = 3.055e9, 30
> bases = genome_bp * depth
> print(f"{bases:.3e} bases, about {2 * bases / 1e9:.0f} GB of FASTQ sequence and quality letters")
> # 9.165e+10 bases, about 183 GB of FASTQ sequence and quality letters
> ```
> One byte per letter, two letters per base. Headers, newlines and the `+` lines add more; compression removes much of it.

> [!question] Exercise 2 (L2)
> Classify, using the NIST service models: (a) a VM on which you install conda and run BWA; (b) a hosted web application where you upload FASTQ files and download a report; (c) a managed service that runs your container images on demand from a job description.

> [!success]- Solution
> (a) IaaS: you manage the operating system and the software. (b) SaaS: the provider runs the whole application, you provide data. (c) PaaS: you provide code (the images and the job description), the provider manages the platform that runs it.[^nist] The boundary is who manages what, not the product's name.

> [!question] Exercise 3 (L2)
> 1,000 independent alignment jobs of 30 minutes each. Compare one rented machine running them one after the other with 100 machines running 10 each, in total time and compute cost, under per-hour linear billing. What could make the second option cost more in practice?

> [!success]- Solution
> One machine: 500 h of wall time, 500 instance-hours. 100 machines: 5 h, still $100 \times 5 = 500$ instance-hours, so the same compute cost a hundred times sooner (rapid elasticity with measured service).[^nist] In practice: start-up time and image download on each machine (billed too), copying the reference to 100 local disks, and any minimum billing period or limit on simultaneous machines in the provider's terms.

> [!question] Exercise 4 (L3, Python)
> With `cloud_cost` and `download_cost`, find how the break-even ratio $p^*$ changes if each sample needs 10 instance-hours instead of 4, and if the results are 5 GB per sample instead of 0.5. Interpret.

> [!success]- Solution
> From the formula, $p^* = \big(p_e(D - R) - p_s G t\big)/H$. With 10 h per sample, $H = 1000$: $p^* = (4950 - 315.6)/1000 \approx 4.63$; compute-heavy projects favor downloading sooner. With 5 GB results, $R = 500$ and $G = 5500$: $p^* = (4500 - 343.75)/400 \approx 10.39$, a small change, because results remain small next to inputs. The data-to-compute ratio $D/H$ is what decides: archives of reads that need little computing per byte are best processed in place.
> ```python
> for hours, res in ((10, 0.5), (4, 5)):
>     storage = n * (gb_per_sample + res) * 0.25 * 0.25
>     print(hours, res, round((download_cost(n * gb_per_sample) - n * res - storage) / (n * hours), 2))
> # 10 0.5 4.63
> # 4 5 10.39
> ```

## Mastery checklist

- [ ] 1 Recognized: I can state the NIST characteristics and service models, and name compute, object storage and egress as the billed resources.
- [ ] 2 Understood: I can explain why computing next to the data saves transfers, and why storage and idle machines keep costing.
- [ ] 3 Practiced: I can write a cost estimate with symbolic prices, compute the break-even between downloading and computing in place, and size the data of a sequencing project.
- [ ] 4 Applied: I run one step of [[10-genomic-pipeline]] on a cloud VM on public SRA data, with a written estimate compared with the actual bill.
- [ ] 5 Explained: I can teach when a cluster or a cloud is the better choice for a given project, with the cost model and its hidden lines.

## References

[^nist]: [[Mell 2011 - The NIST Definition of Cloud Computing]], NIST SP 800-145 (essential characteristics, service and deployment models).
[^langmead]: [[Langmead 2018 - Cloud Computing for Genomic Data Analysis and Collaboration]], *Nature Reviews Genetics* 19(4):208-219.
[^katz]: [[Katz 2022 - The Sequence Read Archive - A Decade More of Explosive Growth]], *Nucleic Acids Research* 50(D1):D387-D390 (cloud availability of SRA data and metadata).
[^kurtzer]: [[Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute]], *PLoS ONE* 12(5):e0177459 (mobility of compute between workstation, cluster and cloud).
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]] (T2T-CHM13, 3.055 Gbp).
