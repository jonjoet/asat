# cc_asat — Assembly Scaffolding and Annotation Transfer

This Nextflow DSL2 pipeline works with fungal and bacterial assemblies. Use
Nextflow 26.04.6 or later with parser v2. Leave `NXF_SYNTAX_PARSER` unset or
set it to `v2`.

## Workflows

`main.nf` calls `preflight` in `utils/params.nf` before dispatching to a workflow.

- `--workflow full` (default) runs `EUK_SCAFFOLD_VALIDATION`. It scaffolds the
  assembly, optionally closes gaps, transfers annotations if a reference GFF
  is supplied and transfer is enabled, and runs QUAST.
- `--workflow annotation_transfer_only` skips scaffolding and gap closing.
  It requires a reference GFF. The legacy `-entry ANNOTATION_TRANSFER_ONLY`
  route works only with parser v1.

Both workflows default to reorientation for bacterial assemblies. Neither
checks closure first ([issue #7](https://github.com/jonjoet/cc_asat/issues/7)).

## Conventions

- Define parameters in `nextflow.config` with underscore names. Keep the
  example YAML and the parameter tables in `docs/usage.md` in sync. Normalize Booleans in `utils/params.nf`
  and use the resulting `options` map in both workflows.
- Keep one process per module under `modules/local/`. Use uppercase process
  names and `include { X as X_VARIANT }` for aliases. Compose processes in
  `subworkflows/local/` and workflows in `workflows/`.
- Set the process resource label and container in the module. Keep publication
  rules in `conf/modules.config`, including the copies to `final_outputs/`.
- Nextflow adds `bin/` to the task PATH. Python helpers write progress to
  stderr and data to stdout or files.

## Annotation transfer

AGAT preprocessing is opt-in for each GFF. Both `fix_reference_gff` and
`fix_vendor_gff` default to false because AGAT can drop features or change
coordinates ([issue #8](https://github.com/jonjoet/cc_asat/issues/8)).

`subworkflows/local/annotation_transfer.nf` filters megagenes before Liftoff.
The primary reference lift omits `-copies`. With `liftoff_copies` enabled,
a second lift detects copies. The [design notes](docs/liftoff-iterative-pipeline-notes.md)
explain why iterative runs use the primary lift.

The annotation-only workflow skips vendor Liftoff when the assembly is
unchanged. With vendor annotations and merging enabled, the primary lift
feeds `MERGE_ITERATIVE` and the optional copies lift feeds `MERGE_FULL`.
See [novel-only merging](docs/novel_only_merge.md) for the iterative option.

- `filter_megagenes.py` checks gene overlap counts and an optional length limit.
- `fix_gff_names.py` looks for informative names on features and their children.
  It and `merge_annotations.py` each define `GENERIC_VALUES` and `GENERIC_PATTERN`.
- `merge_annotations.py` uses shared identifiers and CDS footprint overlap
  for full matches. It divides overlap by the smaller footprint and assigns
  candidates greedily in descending score order.

## Checks

Preview both workflows with the [Quick Start](README.md#quick-start) inputs,
`-profile docker`, and `-preview`. A preview builds the workflow without
running tasks. Use Docker for execution. The three annotation helpers above
use `quay.io/biocontainers/gffutils:0.13--pyh7cba7a3_0`.

Run the standalone scaffold checks from the repository root.

```bash
docker run --rm -v "$PWD/bin:/scripts:ro" python:3.12 python3 /scripts/rename_ragtag_scaffolds.py --self-test
docker run --rm -v "$PWD/bin:/scripts:ro" python:3.12 python3 /scripts/classify_unplaced_contigs.py --self-test
```

Files in `docs/archive/` are historical records. Use the current README for
run instructions.
