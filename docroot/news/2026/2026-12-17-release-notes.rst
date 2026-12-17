BV-BRC 3.60 | Release notes
===========================

**Release candidate:** 3.60.55 · **Previous production version:** 3.59.14 

This release introduces major changes to viral genome organization, influenza data discovery, analysis workflows and the BV-BRC user interface. It also improves data downloads, workspace access, search accuracy and mobile usability.

Release highlights
------------------

-  **Viral genome reorganization:** segmented viral genomes are represented as unified genome records, with individual segments available in the Sequences tab.
- `Influenza Search <https://www.bv-brc.org/searches/InfluenzaSearch>`_: Expanded filters, segment-level criteria and accession searches.expanded filters, segment-level criteria, accession searches and reusable search workflows.
-  **BV-BRC Copilot:** conversational assistance with data discovery and analysis planning, with improved analysis planning and approval controls.
-  **Downloads and workspaces:** unified download wizard, customizable FASTA headers, saved searches and public workspace browsing without signing in.
-  **Archaeopteryx.js 3.29:** updated phylogenetic tree viewer with multiple layouts, metadata-driven visualization, linked sequence and genome-region tracks, interactive tree exploration and flexible export options.
-  **Analysis tools:** Synteny Graph Service, updated tree and alignment workflows, and consistent service submission forms.
-  **Site usability:** improved search accuracy, persistent column preferences, outbreak map filtering and small-screen layouts.

An illustrated release guide with detailed descriptions and examples will be available soon.

Viral genome reannotation and reorganization
--------------------------------------------

Viral genomes are being reannotated using LowVan. For segmented viruses, individual segment records are now grouped into a **single genome record**. For example, an influenza isolate previously represented by eight separate records can now be viewed as one genome containing eight sequences. Genomes are marked **Complete** when the required segments are present and meet the expected length criteria.

-  **Influenza A, B, C and D, plus Bunyaviricetes and Reovirales**, are grouped by isolate (strain name, or host, date and place when there is none). Everything else is annotated as individual genomes.
-  **Genome counts have changed.** The number of influenza A genome records decreases from approximately 1.65 million to 360,000 as individual segment records are grouped into genomes. This does not mean the individual segment sequences have been removed. The individual segments are still there: search, view and download them from the **Sequences** tab, where each carries its segment name (PB2, PB1, PA, HA, NP, NA, M, NS).
-  **Genome quality:** Reannotated viral genomes are assigned a quality rating (*Good* or *Poor*) based on five criteria: ambiguous bases, segment completeness, segment length, protein completeness and protein length.
-  **Genome IDs change.** The old one-record-per-segment genomes are **marked Deprecated before the production release** and **deleted on 30 June 2027**; the new merged genomes have new IDs, so **genome groups that contain old records will not match.** Review and recreate affected genome groups before then. Keep your accession lists, and contact help@bv-brc.org for help recreating a group.
-  **Genome Groups with individual sequence are no longer supported.**
-  **Genome Tree and MSA** take these genomes directly, with a choice of segments per genome group. Use comparable segments (HA with HA).

Important action for users
--------------------------

**June 30, 2027 — removal of deprecated viral genome records.** Review genome groups containing old per-segment genome IDs and recreate affected groups using the new unified records before the deadline. Retain accession lists and contact help@bv-brc.org for assistance. 


Influenza Search
----------------

The updated Influenza Search page makes it easier to find genomes, individual segments and associated metadata.

**Searching**

-  Select **multiple hosts, countries and subtypes** (H, N, full subtype, and influenza B subtype), up to five per field, with the option to remove individual selections.
-  Country options are filtered by the selected continent, and host options by the selected host group, so the lists only offer values that can return results.
-  **Search by GenBank accession**, pasting several at once separated by commas, spaces, semicolons or newlines.
-  Require that a genome **contain all selected segments**, and restrict returned sequences to those segments. Segments can be given by name or by their older numeric labels.
-  Filter sequences by **Complete/Partial status** independently of whether the parent genome is complete, and combine that with sequence-length and complete-genome filters.
-  A **full collection date** filter, with corrected range matching. The vaccine-strain filter was removed because the data cannot support it.

**Results**

-  The fields used in your search are **automatically displayed as columns in your results**, including parent-genome metadata on sequence and protein results, and the relevant accession and status columns.
-  Orthomyxoviridae and their descendants show **Segment** rather than CDS; influenza B shows **Lineage**.
-  Customize the columns in each results tab independently.
-  **Edit Search** in the green action bar (below Guide) returns you to the form with your original selections intact.
-  Your search selections are retained when using the browser Back button, refreshing the page or reopening a bookmark. Very large searches can be restored within the same browser tab.
-  Sequence search summaries now include the genome-level filters used in the search.

Service and tool updates
------------------------

BV-BRC Copilot enhancements
~~~~~~~~~~~~~~~~~~~~~~~~~~~

A conversational assistant for finding data and setting up analyses, reachable from **Tools & Services → AI → BV-BRC Copilot** or as a floating window on any page.

-  **Review and approve proposed actions.** In Plan mode, Copilot prepares an analysis job or genome group for your review before submitting a job or creating a group. You can approve, decline or request changes. Your response is retained if you refresh the page.
-  Multi-step plans show each step and can be approved, skipped or retried individually, with live progress while a step runs.
-  The floating Copilot window adapts to your screen size and remembers your preferred window size.

Copilot availability depends on the deployment.

Synteny Graph
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **Synteny Graph Service:** a new comparative genomics service for exploring conserved gene neighborhoods, genome organization and evolutionary relationships through interactive visualizations.

Menu changes
~~~~~~~~~~~~

-  **Protein Stability Prediction** no longer appears in the Tools & Services menu (desktop or mobile).
-  **Strains** has been removed from the Searches menu, and the **Strains** tab is hidden on genome lists and genome groups because the genome records now include all of the associated data for a given strain. 

Downloads
---------

Unified download wizard
~~~~~~~~~~~~~~~~~~~~~~~

**The DOWNLOAD buttons on the main data tables open a three-step wizard** — choose a data type, choose which records, then set format options. The download button above the table and DOWNLOAD in the green action bar both lead to it, so the two offer the same formats and options. The wizard’s buttons stay on screen on every step.

To download the entire result set, open the wizard without selecting individual records.

Use **Copy curl** to copy a command-line equivalent of your configured download, including the selected data type, records and columns.

Groups and file names
~~~~~~~~~~~~~~~~~~~~~

-  **Download workspace groups.** Select one or more genome groups or feature groups to access the same download options available in results tables. Duplicate records are included only once. Genome and feature groups must be downloaded separately.
-  **Name your download.** Enter a custom file name on the first page of the wizard. Your chosen name is retained when changing formats, and the file extension updates automatically. The name is also included in Copy curl.

FASTA headers
~~~~~~~~~~~~~

-  Choose the fields that make up a FASTA header, set the delimiters between them, or write a **custom format string**.

-  **Save header formats to your workspace** and reuse them, alongside supplied presets where a deployment provides them.

-  Available FASTA header fields are grouped into filterable categories, including virus-specific typing fields. The sequence-ID option displays identifier fields only.

-  Format strings are validated before the download starts.

-  A preview shows the header you will get.

-  Changing the download format updates the file extension while retaining your custom file name.

Saved searches
--------------

Save your search criteria and return to the search later without rebuilding it from the beginning.

-  **SAVE** sits in the green action bar on any results table, available whether or not you have rows selected.
-  Access your saved searches from the **Workspaces** menu.
-  They are stored in your workspace, so they are available from any browser.
-  A saved search **remembers which rows you had selected** (up to 1,000) and re-highlights them when reopened. If some rows no longer match the search, it tells you how many.
-  Reopening one shows the **criteria in the results header**, and for influenza searches offers **Edit Search** to reopen the form with those selections.

Workspaces
----------

-  **Browse public workspaces without signing in.** Open links to public folders, including workshop materials and folders shared in publications, to browse files, open viewers and download data. Actions that require an account are hidden.

-  **Fixed: public genome and feature groups opened empty.** Opening a genome or feature group from someone else’s public folder showed no members.

-  When you look at a folder you only have read access to, the buttons that would write to it (Upload, Add Folder, Delete, Share, Move, Rename, Edit Type) are hidden.

-  Find featured public folders, including the BV-BRC Workshop folder, under **Browse without signing in** or **All Public Workspaces**.

Job submission and the Jobs page
--------------------------------

-  **Consistent input selection.** Most analysis services now display input files alongside Selected Libraries or Selected Genomes, with parameters below. Use a single arrow to add inputs without duplicates. Sample IDs are automatically suggested from read files or accessions unless you enter your own. Comprehensive Genome Analysis and Genome Annotation retain their existing layouts.

-  **Updated service form design.** Analysis services feature clearer headings, consistent labels and controls, and improved spacing. Existing field names and submission requirements are unchanged.

-  **Genome pickers share one label, “Select a Genome”**, across the services (it was “Genome”, “Select genome”, “Individual Genomes” and others). Hovering the **?** beside Selected Genomes explains that genomes and groups are added with the arrow and removed with the **x**.

-  **Comprehensive Genome Analysis and Genome Annotation can predict the organism.** They now use the Similar Genome Finder to suggest the organism for the genome you supply; the “organism mismatch” setting is replaced by the taxonomy’s own source.

-  **Corrected read library selection between jobs.** In RNA-Seq, Fastq Utilities and Variation, libraries from an earlier job could be included in a later one — sometimes the same library two or three times — including across different services in the same browser tab.

-  **Fastq Utilities:** added aligner and host-species selection for host removal, including the new human-removal options.

-  **Jobs page:** completed **PredictStructure** jobs offer a **REPORT** action that opens the generated report.

-  **MetaCATS:** corrected feature accession display, restored rerun details, added a loading indicator while feature groups are added, and an actionable error when a job is too large to run.

-  Completed jobs can be re-run with their previous parameters restored. Bacterial Genome Tree retains its minimum of four and maximum of 100 genomes.

-  Additional form refinements include stable field widths on resize, a stable species-selection layout in Subspecies Classification, removal of the premature HA Subtype selection warning, placement of TreeSort parameters within the form, and persistent input panels when switching between reads and assembled contigs in Metagenomic Binning and SARS-CoV-2 Analysis.

Archaeopteryx.js 3.29 — phylogenetic tree viewer
------------------------------------------------

The Archaeopteryx.js viewer has been upgraded to version 3.29, with corrected labels and control icons and automatic rebuilding when tree input changes. The viewer supports the following capabilities. Controls are displayed according to the data carried by the tree and the selected layout; not every control is available for every tree.

Tree layouts and evolutionary scales
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  **Rectangular, circular and unrooted layouts:** choose the presentation best suited to the tree. Circular layouts carry tip labels to a common outer ring; unrooted layouts use an equal-angle representation.
-  **Phylogram, aligned phylogram and cladogram:** display scaled branch lengths, aligned tip labels or topology alone, subject to layout compatibility.
-  **Time and divergence:** switch between time and substitutions per site for suitable dated trees. A linked clock plot displays tip dates against root-to-tip divergence, with a fitted line whose slope represents the rate.
-  **Scale controls:** display scale bars, distance axes, calendar or geological time axes, node-age bars and grid lines or rings, where supported.
-  Navigate between multiple trees in a file using the tree picker.

Metadata and tree visualization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  Color nodes and labels or assign node shapes using fields carried by the tree, including available taxonomy and metadata.
-  Choose which metadata fields appear in node labels and their order; toggle node names, taxonomy, sequence information, confidence values, branch lengths and internal or external labels.
-  Display node events (speciation and duplication), branch events such as mutations, and support dots for branches with at least 95% support where space permits.
-  Automatically hide overlapping labels, shorten long names, use styles supplied in the tree file, and adjust font size, node size and branch width.
-  **Heat maps:** display numeric tip metadata beside the tree or as concentric rings in circular layouts. Columns can be clustered or manually reordered, with a common color scale.

Sequence alignments, protein domains and genome regions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  **Sequence alignment:** display an available alignment beside a rectangular tree. Sequence logos summarize the residues of the tips currently on screen, allowing clade-specific summaries when exploring a subtree.
-  **Protein domain architectures:** display domain tracks beside tips, adjust track widths and E-value thresholds, and choose domain labels or legends.
-  **Genome regions:** display genes as directional arrows colored by family, align regions on a shared anchor family and mirror regions when needed to preserve anchor orientation. Choose automatic anchoring, a specific family or no anchor; BV-BRC exports carry PGfam and PLfam annotations for family selection.

Interactive tree exploration and search
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  Zoom independently along axes, fit and center the tree, rotate circular views, change label orientation and ladderize branches.
-  Inspect node data, enter a subtree, return to the full tree, collapse or expand clades, swap descendants and ladderize subtrees.
-  Re-root eligible trees using midpoint or MAD rooting, or a selected node’s branch. Time trees and trees marked non-rerootable cannot be re-rooted; warnings identify affected internal-node data before applicable node-based rerooting.
-  Select representative tips from groups of closely related tips. Manual node and descendant-tip selection is available when enabled by the host page.
-  Use two independent searches with field and match-mode selection, OR (comma) and AND (plus) expressions, case-sensitive matching and inverse selection.
-  Access linked database records when an accession is available, and remove tips or subtrees from the displayed tree where permitted.

Downloads and publication-ready graphics
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  **Graphics:** export SVG, PDF or PNG, either as currently displayed or at full tree size. PNG resolution can be set to 2×, 4× or 8×; copy a PNG directly to the clipboard.
-  **Tree files:** export phyloXML (including tree metadata), Newick or Nexus (with alignment where available). Newick can also be copied directly to the clipboard.
-  **Tip data:** export TSV tables containing tip names, taxonomy, sequence information, branch lengths and metadata, or FASTA files containing available molecular sequences. Node-menu actions also allow downloading data or sequences for individual clades.
-  Customize the export filename; the selected format supplies its extension.

Viewer usability and help
~~~~~~~~~~~~~~~~~~~~~~~~~

-  The control panel includes a built-in cheat sheet, tree properties and statistics, light and dark modes, and a hide/show control.
-  Keyboard shortcuts support tree navigation, zooming, layout changes, search, label sizing and other common actions on macOS, Windows and Linux. The shortcut list is available with Command+/ or Ctrl+/.

Phylogenetics and alignment
---------------------------

-  **Genome Tree and MSA accept segmented genome groups**, with per-genome-group segment selection and clearer indication that shared segment controls apply to every added group.
-  **Viral Genome Tree:** fixed column compression and label wrapping.
-  **MSA:** fixed genome ID parsing in results, fixed validation of large uploaded FASTA files, and added navigation for segmented reports. Launching an MSA from the Proteins tab or from the Services menu with proteins selected now keeps your selection.

Genome, feature and taxon views
-------------------------------

-  **Fixed: switching tabs on a filtered genome list returned no results.** Filtering a genome list on anything beyond a taxon — a facet such as segment or collection year, say — and then opening the Sequences, Features or Proteins tab gave an empty table. Those tabs now carry the filter across. Where a tab genuinely cannot apply part of a filter (Epitopes and Serology have no genome link), a banner says which criteria were not applied, and its help text explains why.

-  **Fixed: a page could persist into an unrelated view.** Going from a Bacteria page to an influenza taxon left the Bacteria panels and header on screen underneath the new content.

-  **Fixed: the column picker was missing** from grids without a Select Columns toolbar, including the Experiments and Biosets tabs.

-  **Fixed: the subsystem pie chart was empty for private genomes.**

-  **Filter genomes by annotation method.** The filter panel has an **Annotation Method** box (values such as GenBank, LowVan and VIGOR4, with counts) that appears when the current genomes carry the field, as the reannotated viral data does. It is also a hidden-by-default column under *Annotation Statistics* in **Select Columns**, and is offered in genome table downloads.

-  **Your column choices are remembered in your workspace** and follow you between browsers; signed-out visitors are told their choices stay in the browser. Influenza genome lists offer a column set suited to influenza.

-  **Fixed: clicking Collection Year values and pressing APPLY filtered nothing** on a taxon’s Genomes tab.

-  **A summary with no records now collapses to its message.** The Reference / Representative Genomes section, for example, no longer leaves a large blank block under “No record found”.

-  **Compare Region Viewer** offers *Systems-ortholog groups (SOGs)* as a colouring method.

-  **Genome browser:** RNA-Seq jobs run with the **Host** recipe produced BAM files whose tracks appeared empty. Those tracks now display.

-  Collection-date range searches include year-only dates within the selected range; the results grid and page header counts should agree.

Searching
---------

Search improvements make it easier to find records using organism names, identifiers and other text containing punctuation or special characters.

-  **Improved text searches:** apostrophes, hyphens, parentheses and other special characters are retained in search terms, including names such as ``Influenza A virus (A/Shanghai/02/2013(H7N9))``.
-  **Improved filters:** corrected filtering for values containing punctuation, including previously bookmarked searches.
-  **Genome length:** corrected range filtering in Antibiotics, Features, Sequences, Proteins and Transcriptomic Experiments searches.
-  **Subsystem and Protein Structure searches:** corrected text searches. Subsystem Role requires the full role name, while Description matches words in the structure title.
-  **Search suggestions:** improved partial-text matching in genome name, taxonomy, PDB ID and user selection fields.

Outbreak page improvements
--------------------------

-  **H5N1:** map popups display host counts; selecting a host opens the Genomes tab filtered by host and location.
-  **Mpox and Measles:** selecting a clade (Mpox) or subclade (Measles) in a map popup opens the corresponding filtered genome results.

Mobile usability
----------------

BV-BRC now offers improved navigation and readability on smaller screens in both portrait and landscape orientations.

-  **Portrait:** data tables keep readable column widths and **scroll sideways** instead of squeezing every column to a sliver. Overview pages and their tab strip scroll sideways too, so the tabs past the fifth can be reached.
-  **Landscape:** the header, path, toolbar and footer are compacted so data rows are visible. The taxon or feature path (a feature can sit under eight levels of taxonomy) is a single line you can scroll, opened at the current item.
-  **The green action bar starts collapsed to a narrow handle** on a phone; tap the arrow to open it. On a phone the detail panel starts hidden and the handle is the only hide control.
-  Workspace pages wrap their header and give the file list room for its Name column.

Reliability and performance
---------------------------

-  **Improved handling of busy services (where enabled).** BV-BRC can automatically retry requests when the data service is busy and display a notice while you wait. Unsuccessful requests are identified rather than appearing as empty results.
-  A query matching too many genomes to process returns an explanatory message suggesting a narrower filter, instead of an error or an empty table.

-  **Infinite-scrolling data tables (where enabled).** Results load as you scroll, rather than requiring you to move between numbered pages. A row counter and loading indicator help you track your position in large datasets.

-  **Row numbers** make it easier to track your position in results tables, when enabled.

-  **Home Screen app mode (where enabled):** Add BV-BRC to your phone’s home screen for a more app-like browsing experience, with dedicated Back and Refresh controls.

-  Infinite-scrolling tables also correct the loaded-row display for very small result sets.


Contributors
------------

Clark Cucinell, Robert Olson, Nicole Bowers, Mehmet O. Kuscuoglu, Andrew Warren, Chris Escobar, Andreas Wilke, and J. Sheriff.

