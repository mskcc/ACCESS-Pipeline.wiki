Building off of the [CWL Recommended Best Practices](http://www.commonwl.org/user_guide/rec-practices/)


### 1. Include comments to describe what happens in steps:
```
steps:

  ####################
  # Adapted Module 1 #
  ####################

  module_1_innovation:
```

### 2. Name inputs with `program__parameter_name`
e.g.
```
md__assume_sorted: true
```

### 3. Create reusable sub workflows to prevent overly-long `.cwl` files:
```
  compute_bam_metrics_1:
    run: ./waltz/waltz-workflow.cwl <-- Using the same workflow 2x
    in:
      input_bam: previous_step_1/bam
    out: [pileup, waltz_output_files]

  compute_bam_metrics_2:
    run: ./waltz/waltz-workflow.cwl <-- Using the same workflow 2x
    in:
      input_bam: previous_step_2/bam
    out: [pileup, waltz_output_files]
```

### 4. `File` vs `string` types 

Use `File` if you're dealing with a file, not a `string`. This will give better validation, and allow for cloud-based file storage such as `s3://` or `gs://`

### 5. Use consistent spacing. Organize inputs logically
```
<single newline between workflow properties (inputs, outputs, steps)>
inputs:
<single newline after header for workflow property with many children>
  title_file: File
  fastq1: File[]
  fastq2: File[]
  sample_sheet: File[]
<single newlines to group inputs into logical sections>
  reference_fasta: string
  reference_fasta_fai: string

  # Marianas Clipping
  umi_length: int
  output_project_folder: string

  # Module 1
  adapter: string[]
```

### 6. Use more concise syntax if available:
##### Prefer `type: File[]` as opposed to:
```
type:
  type: array
  items:
    type: File
```
##### Prefer `type: string?` as opposed to:
```
type:
- 'null'
- string
```

##### Prefer simpler valueFrom syntax
```
    java_8:
      valueFrom: $(inputs.run_tools.java_8)
```
instead of
```
    java_8:
      valueFrom: ${return inputs.run_tools.java_8}
```

### 7. Avoid complicated JavaScript
We have attempted to utilize `ExpressionTool` and JS expressions in `valueFrom` to do complicated pairing operations such as the following:
```
cwlVersion: v1.0

class: ExpressionTool

requirements:
  InlineJavascriptRequirement: {}
  ResourceRequirement:
    ramMin: 2000

inputs:

  bams: File[]
  patient_ids: string[]

outputs:

  grouped_bams:
    type:
      type: array
      items:
        type: array
        items: File

  grouped_patient_ids:
    type:
      type: array
      items: string

expression: |
  ${
    var found;

    // This will become a list of lists,
    // with each sublist holding all Bams for that patient
    var grouped_bams = [];

    // This is a list with patient IDs that correspond to these bams^
    var matching_patient_ids = [];

    // For each Bam in our input Bams
    for (var i = 0; i < inputs.bams.length; i++) {

      found = false;
      var current_patient_id = inputs.patient_ids[i];

      // Check the patient IDs for the Bam groups we've created
      for (var j = 0; j < grouped_bams.length; j++) {

        // If the current Bam's patient ID matches this group's patient ID
        if (matching_patient_ids[j] === current_patient_id) {

          // Add it to this group
          grouped_bams[j].push(inputs.bams[i]);
          found = true;

        }
      }

      // If we didn't find this patient ID in any of our groups,
      if (!found) {

        // add a new group with this bam,
        grouped_bams.push([inputs.bams[i]]);

        // and add a new corresponding patient ID
        matching_patient_ids.push(current_patient_id);

      }
    }

    return {
      "grouped_bams": grouped_bams,
      "grouped_patient_ids": matching_patient_ids
    };
  }
```

While this is the only method of performing complicated pairing / grouping logic of workflow inputs, it is hard to test (apart from pasting into a JS interpreter such as Node or Chrome). If it's necessary to include such tools, it's best to keep well-commented and documented exactly what the inputs and outputs should be. 

In addition, `console.log()` is not currently supported. If anyone has any suggestions / improvements they are welcome. 