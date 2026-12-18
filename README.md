# cc_asat — Assembly Scaffolding and Annotation Transfer

Nextflow pipeline that scaffolds microbial de novo assemblies against a reference genome, closes gaps, transfers annotations with identity-based merging, and runs QC. Supports fungal and bacterial genomes.

## Pipeline steps

The default `--workflow full` route (`EUK_SCAFFOLD_VALIDATION`) has two logical tracks — assembly processing and annotation transfer — plus a QC step.

### Assembly processing

1. **RagTag Correct** (optional) — Error-corrects the assembly using long reads.
2. **RagTag Scaffold** — Orders and orients contigs against the reference. Contigs RagTag cannot anchor (e.g. plasmids absent from the reference) are kept in the main FASTA and listed in `scaffold/{sample}_unplaced_contigs.tsv`.
3. **TGS-GapCloser** (conditional on `--reads`) — Closes gaps using long reads.
4. **RagTag Patch** (optional) — Fills remaining gaps from reference sequence.
5. **dnaapler** (conditional) — Reorients circular contigs to a canonical start (dnaA for bacterial chromosomes, other markers via mode selection).
6. **seqtk seq** — Wraps the final FASTA to 80 columns for broad tool compatibility.

Once the final assembly is produced, **annotation transfer** runs if `--reference_gff` was provided, and **QUAST** runs at the end to report assembly metrics (plus gene-structure metrics when a reference GFF is available).

`--workflow annotation_transfer_only` skips scaffolding and gap closing, optionally applies dnaapler, then runs annotation transfer and QUAST on a pre-existing assembly. This route requires `--reference_gff`; `--organism_type` may be omitted.

### Annotation transfer

For each input GFF (reference, and optionally vendor):

1. **AGAT GFF fix** (optional, per input) — For inputs that need preprocessing, set `--fix_reference_gff true` or `--fix_vendor_gff true`. Both default to `false`.
2. **Megagene Filter** — Removes artifactual mega-genes (common AGAT artifact).
3. **Liftoff** — Lifts annotations onto the final assembly, including genes and non-gene features (LTRs, transposable elements, repeats, etc. — see `--liftoff_feature_types`). The reference is lifted twice by default: once without `-copies` (primary, iterative-safe) and once with `-copies` (copy detection). Vendor is lifted once.
4. **Name Fix** (optional) — Replaces generic feature names with informative alternatives.

If `--vendor_gff` is provided, the reference and vendor lifted GFFs are merged by identity (see below).

The dual Liftoff approach produces two merged GFFs when vendor annotations are provided:
- **Full merge** (`*_merged.gff3`) — Uses the copies Liftoff output. Contains detected duplications. Best for analysis of the current genome.
- **Iterative merge** (`*_merged_iterative.gff3`) — Uses the primary (no copies) Liftoff output. Clean IDs, safe as reference input for subsequent pipeline runs.

A **copy report** (`*_copy_report.txt`) lists features detected as extra copies.

## Quick start

You need Nextflow 26.04.6 or later and Docker. The pipeline is sized for yeast
(~12 Mb, ~6000 genes) and bacterial (~1-10 Mb) genomes. Singularity and Conda
profiles exist but are untested (see [profiles](docs/usage.md#profiles)).

Copy [assets/params.example.yaml](assets/params.example.yaml) to `params.yaml`,
fill in your input paths, and run:

```bash
./run.sh params.yaml                       # Docker by default
./run.sh params.yaml -resume               # trailing arguments go to Nextflow
```

Set `workflow: full` (the default) or `workflow: annotation_transfer_only` in the
YAML. `run.sh` works from any directory, and relative paths, `work/`, and
`results/` stay in your current directory. Set `NEXTFLOW=/path/to/nextflow` to
use a specific launcher.

You can also call Nextflow directly:

### 1. Annotation transfer only (no scaffolding)

Transfer annotations from a reference to your assembly:

```bash
nextflow run main.nf --workflow annotation_transfer_only \
    --assembly      my_assembly.fasta \
    --reference     ref.fasta \
    --reference_gff ref.gff3 \
    --organism_type fungal \
    --sample_name   my_strain \
    -profile        docker
```

Add `--vendor_gff vendor.gff` to merge vendor annotations, such as those
delivered with a sequencing provider's assembly, alongside the reference lift.

### 2. Full workflow with vendor merge

Scaffold, gap-close, and merge reference + vendor annotations:

```bash
nextflow run main.nf \
    --assembly       assembly.fasta \
    --reference      ref.fasta \
    --reference_gff  ref.gff3 \
    --vendor_gff     vendor.gff \
    --organism_type  fungal \
    --reads          reads.fastq.gz \
    --sample_name    my_strain \
    -profile         docker
```

### 3. Iterative run (using previous output as reference)

Feed the iterative-safe merged GFF from a previous run back as reference input:

```bash
nextflow run main.nf \
    --assembly       new_assembly.fasta \
    --reference      prev_run_final.fasta \
    --reference_gff  prev_run_merged_iterative.gff3 \
    --vendor_gff     new_vendor.gff \
    --organism_type  fungal \
    --reads          reads.fastq.gz \
    --liftoff_copies false \
    --merge_novel_only true \
    --sample_name    my_strain_v2 \
    -profile         docker
```

`--liftoff_copies false` skips the copies Liftoff run (copy suffixes from a prior run would compound). `--merge_novel_only true` passes reference features through unchanged, only adding unmatched vendor features.

## Outputs

```
results/
  annotation_transfer/
    agat/                                # Only if AGAT preprocessing is enabled
    megagene_filter/
      reference/
      vendor/                            # if --vendor_gff
    liftoff/
      reference/                         # Primary Liftoff (no copies)
      reference_copies/                  # Copies Liftoff (if --liftoff_copies)
      vendor/                            # if --vendor_gff
    copy_analysis/                       # if --liftoff_copies
      {sample}_copy_report.txt
    fix_names/                           # if --fix_generic_names
      reference/
      reference_copies/
      vendor/
    merged/                              # if --vendor_gff and not --skip_merge
      {sample}_merged.gff3              # Full merge (from copies Liftoff)
      {sample}_merged_iterative.gff3    # Iterative merge (from primary Liftoff)
      {sample}_merge_summary.txt
      {sample}_merge_iterative_summary.txt
  correct/                               # if --run_correct
  scaffold/
    {sample}_unplaced_contigs.tsv        # Contigs RagTag left unplaced (also in final_outputs/)
  gapclosed/                             # if --reads
  dnaapler/                              # if reorientation enabled
  patch/                                 # if --fill_gaps_from_ref
  qc/
    {sample}_quast_results/
  final_outputs/
    {sample}_final.fasta
    {sample}_reference_liftoff.gff3      # Primary ref Liftoff (no copies)
    {sample}_merged.gff3                 # Full merge
    {sample}_merged_iterative.gff3       # Iterative merge (safe for reuse)
    {sample}_copy_report.txt             # Copy analysis
  pipeline_info/
```

### Merge summary

The merge summary reports:
- **Full matches**: Genes matched by both CDS overlap and identifier — merged into single features
- **Partial matches (position only)**: CDS overlap but no shared identifier — both kept
- **Partial matches (identifier only)**: Shared identifier but no CDS overlap — both kept
- **Unmatched**: Present in only one source — kept as-is

Features are tagged with `annotation_source=merged|reference|vendor` and, for merged features, `ref_id=` and `vendor_id=` attributes.

## Limitations

- Both workflows reorient bacterial assemblies by default without checking that
  they are closed. This can turn unresolved ends into an unsupported gapless join.
  Use `--reorient_assembly false` if closure is uncertain
  ([issue #7](https://github.com/jonjoet/cc_asat/issues/7)).
- AGAT preprocessing is off by default because it can drop features and change
  gene coordinates before Liftoff
  ([issue #8](https://github.com/jonjoet/cc_asat/issues/8)). Turn it on per input
  with `--fix_reference_gff true` or `--fix_vendor_gff true`.

## More documentation

- [docs/usage.md](docs/usage.md): the `run.sh` wrapper, all parameters, profiles,
  parameter files and parser versions, resource requests, and scaffold naming and
  the unplaced-contig table.
- [docs/liftoff-iterative-pipeline-notes.md](docs/liftoff-iterative-pipeline-notes.md):
  why the reference is lifted twice.
- [docs/novel_only_merge.md](docs/novel_only_merge.md): novel-only merge mode for
  iterative runs.
- [docs/archive/](docs/archive/): older plans and the archived PR #4 verification harness.

## License

MIT. See [LICENSE](LICENSE).
