# Influenza Reassortment Analysis Service

## Overview

The idea behind the Influenza reassortment analysis tool "TreeSort" is the observation that *if there is no reassortment, then the evolutionary histories of different segments should be identical*. TreeSort then uses a phylogenetic tree for one segment (e.g., the HA influenza A virus segment) as an evolutionary hypothesis for another segment (e.g., the NA segment). We will refer to the first segment as the *reference* and the second segment as the *challenge*. By trying to fit the sequence alignment of the challenge segment to the reference tree, TreeSort identifies points on that tree, where this evolutionary hypothesis breaks. The "breaking" manifests in the mismatch between the divergence time on the reference tree (e.g., 1 year divergence between sister clades) and an unlikely high number of substitutions in the challenge segment that are required to explain the reference tree topology under the null hypothesis of no reassortment.

TreeSort has demonstrated very high accuracy in reassortment inference in simulations (manuscript in preparation). TreeSort can process datasets with tens of thousands of virus strains in just a few minutes and can scale to very large datasets with hundreds of thousands of strains. (This overview is from [https://github.com/flu-crew/TreeSort/blob/main/README.md](https://github.com/flu-crew/TreeSort/blob/main/README.md))

#### **NOTE**
The current version of TreeSort can ONLY be used with nucleotide sequences of an Influenza virus. 
In the future, we plan to update the service to support other segmented viruses.

## See Also
  * [TreeSort Service](https://www.bv-brc.org/app/TreeSort)
  * TreeSort Service Tutorial (coming soon)

## Using TreeSort
In the main menu, **Influenza Reassortment Analysis** is located under **TOOLS & SERVICES** and **Viral Tools**.

  * *Note: You must be logged into BV-BRC to use this service.*

![TreeSort Menu](../images/treesort_menu.png)

In the screenshot below, the help text has been removed for clarity.

![TreeSort Parameters](../images/treesort_parameters.png)

## Input sequences

TreeSort requires a minimum of 10 isolates and each isolate should have a sequence for every segment you want to include in the analysis. The isolate sequences can be selected from your workspace as a FASTA file or a genome group. 

   ### FASTA file
   To provide a FASTA file for analysis, make sure "Select FASTA file" is selected. Click on the folder icon to the right of the file input field to select an existing FASTA file in your workspace or upload a new one. 
   
   **NOTE:** TreeSort has **very** specific requirements for the format of identifiers, segments, and dates in the headers (deflines) of your FASTA file. **If the following instructions are not followed, your FASTA file can't be submitted for analysis!**

   - TreeSort accepts the following identifier formats:
      - A BV-BRC sequence identifier like `1293898.11.con.0002`
      - A standard Influenza strain name starting with A, B, C, or D followed by 3 to 5 spans of text inside / characters. For example: `A/swine/Iowa/A02635718/2021`
      - A standard FASTA identifier (everything to the left of the first space)
      - All text before the first | character
      - An identifier starting with `EPI_ISL_` followed by a numeric (integer) value

   - **Note**: Isolate identifiers that contain a space, comma, colon, or left and right parentheses will be rejected!
   - Segment names in the FASTA file headers are limited to PB2, PB1, PA, HA, NP, NA, MP, and NS
   - The segment name must be surrounded by **|** characters and can be followed by a date in the format `YYYY-MM-DD`. For example:
      `>A/swine/Michigan/A02635726/2021|1B.2.1|1998B|TTTPPT|HA|2021-04-23`
   where the segment is **HA** and the date is **2021-04-23** (April 23, 2021).

   After you select a FASTA input file, it will be automatically validated, and a summary of the validation results and potential issues will be displayed below the file input field. Please confirm that the summary is consistent with the contents of your file.
   
   ### Genome group
   To provide a BV-BRC genome group of Influenza genomes, make sure "Genome group" is selected. Click on the folder icon to the right of the file input field, go to the "Genome Groups" directory in the "Home" directory of your workspace, and select a group for analysis.

## Output folder
A directory in your workspace where TreeSort will create the "Output name" directory and populate it with the results files.

## Output name
TreeSort will create a directory with this name under "Output folder" and populate it with result files. This name will also be used for the Nexus (*output name*.tre) and PhyloXML (*output name*.xml) tree files.

## Reference segment
Reassortment events are acquisitions of 1 or more novel segments relative to this (fixed) reference segment.

## Segments
Select at least 2 segments to include in the analysis.

## Advanced options
![TreeSort Advanced Options](../images/treesort_advanced_options.png)

## Inference method
   * **local**: (default)
   * **mincut**: The mincut method:
     - Always determines the most parsimonious reassortment placement, even in ambiguous circumstances.
     - Uses the reassortment test to cut the reference phylogeny into the optimum (smallest) number of non-reassorting parts with theoretical guarantees on optimality.
     - Is more robust than the current "local" method in many instances, and does not result in "uncertain" reassortment inferences with the '?' annotation.

## Reference tree inference method
The tool that will be used to infer the reference tree:

* **FastTree**: (default)
  - Infers approximately-maximum-likelihood phylogenetic trees from alignments of nucleotide or protein sequences.
  - Can handle alignments with up to a million of sequences in a reasonable amount of time and memory.
  - [https://morgannprice.github.io/fasttree/](https://morgannprice.github.io/fasttree/)

* **IQ-Tree** (recommended for better accuracy)
  - A fast search algorithm ([Nguyen et al., 2015](https://academic.oup.com/mbe/article/32/1/268/2925592)) to infer phylogenetic trees by maximum likelihood.
  - [https://iqtree.github.io/](https://iqtree.github.io/)

## Allowed deviation
Maximum deviation from the estimated substitution rate within each segment. The default is 2: The substitution rate on a particular tree branch is allowed to be twice as high or twice as low as the estimated rate. The default value was estimated from the empirical influenza A data.

## P-value threshold
The cutoff p-value for the reassortment tests: the default is 0.001 (0.1 percent). You may want to decrease or increase this parameter depending on how stringent you want the analysis to be.

## Clades filename
The path to an output file where clades with evidence of reassortment will be saved.

## Estimate molecular clock rates for different segments
Estimate molecular clock rates for different segments, assuming equal rates.

## Collapse near-zero length branches into multifurcations
Collapse near-zero length branches into multifurcations (by default, TreeSort collapses all branches shorter than 1e-7 and then optimizes the multifurcations).


## Buttons

![Buttons](../images/treesort_buttons.png)

- **Reset:** Resets the input form to default values
- **Submit:** Launches the classification job. A message will appear below the box to indicate that the job is now in the queue.

![Job Submission Message](../images/treesort_successful_submission.png)

## Output Results

![Job Status Bar](../images/treesort_job_status.png)

Clicking the Jobs indicator at the bottom of the BV-BRC page opens the Jobs Status page, which displays all current and previous service jobs and their statuses.

![Job List](../images/treesort_job_list.png)

Once the job has completed, you can view the results by double-clicking the job or clicking the "View" button on the green vertical Action Bar on the right-hand side of the page.

![Job Results](../images/treesort_results.png)

The Job Result page contains two sections:
* The TreeSort Job Result: Details about the job including its ID, its start, end, and run times, and the parameters that were used when the job was submitted (click on the arrow next to "Parameters" to view the job description formatted as JSON).
* Result files generated by the TreeSort service and saved in your Workspace. The best place to start is the analysisResults.html page (see details below).

### Result files
* **analysisResults.html**: An overview of the analysis results with links to all files generated by TreeSort, descriptions of the file types, and guidance on how to interpret the result data. It can be accessed by clicking on the "view" icon (an eye) to the right of the Job Details, or by clicking directly on the page icon to the left of **analysisResults.html** in the list of result files.
* **reassortments.csv**: A spreadsheet containing the analysis results for every isolate/strain that was included in the input FASTA file. For each strain, the "is_reassorted" column will contain a "Y" if reassortment is inferred, and the "is_uncertain" column indicates the uncertainty of the inference. The remaining columns represent the segments found in the input FASTA file. If reassortment is inferred for that strain, the reassorted segment's column will contain the number of nucleotides that differ from the previous strain.
* **<*output name*>.xml**: An annotated tree file in PhyloXML format where *output name* is the text that was entered in the **Output name** field. Clicking on this file's link in the analysisResults.html file will open the PhyloXML file in the interactive Archaeopteryx viewer, providing advanced tree visualization tools.
* **<*output name*>.tre**: An annotated tree file in Nexus format where *output name* is the text that was entered in the **Output name** field.
* The **files** folder contains segment-specific intermediate files generated by TreeSort before performing the analysis.

### Segment-specific files
These files are generated for every virus segment included in the analysis, where *segment name* is PB2, PB1, PA, HA, NP, NA, MP, or NS.
* **<*segment name*>-input.fasta.aln**
* **<*segment name*>-input.fasta.aln.dates.csv**
* **<*segment name*>-input.fasta.aln.rooted.tre**
* **<*segment name*>-input.fasta.tre**

* **<*segment name*>-input.fasta.aln.treetime** is a folder that contains the following files:
   * **outliers.tsv**
   * **root_to_tip_regression.pdf**
   * **rtt.csv**


## Action Buttons
After selecting one of the output files by clicking it, a set of options becomes available in the vertical green Action Bar on the right side of the table. These include:

* **Hide/Show:** Toggles (hides) the right-hand side Details Pane.
* **Guide** Link to the corresponding User Guide
* **Download:** Downloads the selected item.
* **View** Displays the contents of the file. Depending on the file type, the contents might be displayed as rendered HTML, plain text, a table (CSV and TSV files), or in a tree viewer.
* **Delete** Deletes the file.
* **Rename** Allows renaming of the file.
* **Copy:** Copies the selected items to the clipboard.
* **Move** Allows moving of the file to another folder.
* **Edit Type** Allows changing of the type of the file in terms of how BV-BRC interprets the content and uses it in other services or parts of the website. Allowable types include unspecified, contigs, nwk, reads, differential expression input data, and differential expression input metadata.

More details are available in the [Action Buttons](https://bv-brc.org/docs/user_guides/action_buttons.html) user guide.

## References

1. Alexey Markin, Catherine A. Macken, Amy L. Baker, Tavis K. Anderson, "Revealing reassortment in influenza A viruses with TreeSort"
[bioRxiv 2024.11.15.623781](https://www.biorxiv.org/content/10.1101/2024.11.15.623781v1); doi: https://doi.org/10.1101/2024.11.15.623781

2. GitHub: [https://github.com/flu-crew/TreeSort](https://github.com/flu-crew/TreeSort)





