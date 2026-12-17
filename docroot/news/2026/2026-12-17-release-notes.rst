BV-BRC 3.60 \| Release notes
============================

**Release candidate:** 3.60.55 (alpha) · **Previous production version:** 3.59.14 

This release introduces major changes to viral genome organization, influenza data discovery, analysis workflows and the BV-BRC user interface. It also improves data downloads, workspace access, search accuracy and mobile usability.

Release highlights
------------------

-  **Viral genome reorganization:** segmented viral genomes are represented as unified genome records, with individual segments available in the Sequences tab.
-  **Influenza Search:** expanded filters, segment-level criteria, accession searches and reusable search workflows.
-  **BV-BRC Copilot:** conversational assistance with data discovery and analysis planning, subject to deployment of the matching API.
-  **Downloads and workspaces:** unified download wizard, customizable FASTA headers, saved searches and public workspace browsing without signing in.
-  **Archaeopteryx.js 3.29:** updated phylogenetic tree viewer with multiple layouts, metadata-driven visualization, linked sequence and genome-region tracks, interactive tree exploration and flexible export options.
-  **Analysis tools:** Synteny Graph Service, updated tree and alignment workflows, and consistent service submission forms.
-  **Site usability:** improved search accuracy, persistent column preferences, outbreak map filtering and small-screen layouts.


Viral genome data: segmented viruses are now one genome
-------------------------------------------------------

Viral genomes are being reannotated with LowVan, and the separate GenBank records of a **segmented virus are merged into a single genome**. An influenza isolate that was eight genome records, each marked Partial, is now one genome with eight sequences, annotated together and marked **Complete** when it has the right segments at the right lengths.

-  **Influenza A, B, C and D, plus Bunyaviricetes and Reovirales**, are grouped by isolate (strain name, or host, date and place when there is none). Everything else is annotated as individual genomes.
-  **Counts change.** Influenza A drops from about 1.65 million genome records to about 360,000 because eight records become one. The individual segments are still there: search, view and download them from the **Sequences** tab, where each carries its segment name (PB2, PB1, PA, HA, NP, NA, M, NS).
-  **Each genome has a quality** (*Good* or *Poor*) from five checks: ambiguous bases, segment completeness, segment length, protein completeness and protein length.
-  **Genome IDs change.** The old one-record-per-segment genomes are **marked Deprecated before the production release** and **deleted on 30 June 2027**; the new merged genomes have new IDs, so **genome groups that contain old records will not match.** Review and recreate affected genome groups before then. Keep your accession lists, and contact help@bv-brc.org for help recreating a group.
-  **Sequence groups are no longer supported.**
-  **Genome Tree and MSA** take these genomes directly, with a choice of segments per genome group. Use comparable segments (HA with HA).

Important action for users
--------------------------

**June 30, 2027 — removal of deprecated viral genome records.** Review genome groups containing old per-segment genome IDs and recreate affected groups using the new unified records before the deadline. Retain accession lists and contact help@bv-brc.org for assistance. Sequence groups are no longer supported.


Influenza Search
----------------

The influenza search page was rebuilt over several releases. Together:

**Searching**

-  Select **multiple hosts, countries and subtypes** (H, N, full subtype, and influenza B subtype), up to five per field, shown as removable chips.
-  Country options are filtered by the selected continent, and host options by the selected host group, so the lists only offer values that can return results.
-  **Search by GenBank accession**, pasting several at once separated by commas, spaces, semicolons or newlines.
-  Require that a genome **contain all selected segments**, and restrict returned sequences to those segments. Segments can be given by name or by their older numeric labels.
-  Filter sequences by **Complete/Partial status** independently of whether the parent genome is complete, and combine that with sequence-length and complete-genome filters.
-  A **full collection date** filter, with corrected range matching. The vaccine-strain filter was removed because the data cannot support it.

**Results**

-  The attributes you searched on are **added as result columns automatically**, including parent-genome metadata on sequence and protein results, and the relevant accession and status columns.
-  Orthomyxoviridae and their descendants show **Segment** rather than CDS; influenza B shows **Lineage**.
-  Column visibility is kept independent between grids, so changing columns in one tab no longer alters another.
-  **Edit Search** in the green action bar (below Guide) returns you to the form with your original selections intact.
-  Your selections survive **browser Back, refresh and bookmarking**. Very large searches fall back to restoring within the same tab.
-  Search summaries show the genome filters that were joined into a sequence search.

New services and tools
----------------------

BV-BRC Copilot (AI assistant)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A conversational assistant for finding data and setting up analyses, reachable from **Tools & Services → AI → BV-BRC Copilot** or as a floating window on any page.

-  **Nothing runs without your approval.** In Plan mode the assistant prepares a job or a genome group and asks before anything is submitted or written. You can approve it, decline, or ask for a change. Your answer survives a page reload.
-  Multi-step plans show each step and can be approved, skipped or retried individually, with live progress while a step runs.
-  The floating window resizes with the browser and remembers its size; on a narrow screen the sidebar collapses and the input bar reflows.

..

   Copilot requires the matching Copilot API service to be deployed. Where that service is unavailable, the rest of the site is unaffected.

Synteny Graph — major update
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Substantially expanded: new data types, a reworked interface, and a new phylogenetic-tree rendering in the graph viewer.

Menu changes
~~~~~~~~~~~~

-  **Protein Stability Prediction** no longer appears in the Tools & Services menu (desktop or mobile).
-  **Strains** has been removed from the Searches menu, and the **Strains** tab is hidden on genome lists and genome groups. Both are marked in the code as temporary.

Downloads
---------

A single download wizard
~~~~~~~~~~~~~~~~~~~~~~~~

**The DOWNLOAD buttons on the main data tables open a three-step wizard** — choose a data type, choose which records, then set format options. The download button above the table and DOWNLOAD in the green action bar both lead to it, so the two offer the same formats and options. The wizard’s buttons stay on screen on every step.

It also works with **nothing selected**, in which case the download covers the whole result set.

**Copy curl** gives you the equivalent command line for the download you have configured, matching the data type, records and columns on screen.

Groups and file names
~~~~~~~~~~~~~~~~~~~~~

-  **Selected genome or feature groups download through the wizard.** Selecting groups in a workspace folder opens the same wizard as a table, with the same formats, FASTA headers, column choices and Copy curl, instead of the old Text / CSV / Excel menu (one group, 25,000 rows at most). **Several groups of the same kind download as one set**; a genome in more than one group appears once. A mix of genome and feature groups cannot share a download, so the action is not offered for that selection.
-  **Name your download.** The first page has a **File name** field. It follows the chosen format until you type a name and keeps yours after that; the extension comes from the format. The name is used for the saved file and in Copy curl.

FASTA headers
~~~~~~~~~~~~~

-  Choose the fields that make up a FASTA header, set the delimiters between them, or write a **custom format string**.

-  **Save header formats to your workspace** and reuse them, alongside supplied presets where a deployment provides them.

-  The field list comes from the API, so it matches what the collection actually offers. A genome feature download offers 77 fields, so they are **grouped and filterable** — the virus typing fields have a section of their own rather than sitting in one long alphabetical run. The sequence-ID choice offers only identifier fields.

-  Format strings are validated before the download starts.

-  A preview shows the header you will get.

-  Workspace group downloads default to ``BVBRC_<collection>`` as the file name; changing the format updates the extension while retaining a custom base name.

Saved searches
--------------

You can save a set of search results and return to it later.

-  **SAVE** sits in the green action bar on any results table, available whether or not you have rows selected.
-  Saved searches are listed under the **Workspaces** menu, like favorites, with a scrollbar when there are many.
-  They are stored in your workspace, so they are available from any browser.
-  A saved search **remembers which rows you had selected** (up to 1,000) and re-highlights them when reopened. If some rows no longer match the search, it tells you how many.
-  Reopening one shows the **criteria in the results header**, and for influenza searches offers **Edit Search** to reopen the form with those selections.

Workspaces
----------

-  **Signed-out visitors can browse public workspace folders.** A link to a public folder — workshop material, a folder cited in a paper — now opens without signing in: you can browse subfolders, open viewers and download files. Actions that need an account (upload, rename, share, rerun, run a service, favorites) are hidden. The **Workspaces** menu shows *“Please sign in to view your private workspaces”* and an **All Public Workspaces** link; the page lists a short set of featured folders, because the Workspace service does not list every public workspace to an anonymous caller.

-  **Fixed: public genome and feature groups opened empty.** Opening a genome or feature group from someone else’s public folder showed no members.

-  When you look at a folder you only have read access to, the buttons that would write to it (Upload, Add Folder, Delete, Share, Move, Rename, Edit Type) are hidden.

-  Signed-out navigation includes a **Browse without signing in** list with All Public Workspaces and featured folders, including the BV-BRC Workshop folder by default. The ``/workspace/`` landing page opens the public workspace listing for anonymous visitors.

Job submission and the Jobs page
--------------------------------

-  **One layout for read and genome inputs.** Forms that take reads or genomes now have an **Input File** box beside a **Selected Libraries** (or **Selected Genomes**) box of the same height, with **Parameters** full width below. Each form has a single arrow, **Send to Selected Libraries / Genomes**, instead of one button per input: it adds whatever you filled in, skips what is already listed, clears the inputs, and says when there is nothing new to add. Sample ID, Condition and the SRA fields appear once at the top of Input File, and Sample ID fills in from the read file or accession unless you typed one. About 34 services use it, including Genome Assembly, Taxonomic Classification, Variation Analysis, RNA-Seq, the SARS-CoV-2 services, Comparative Systems, Comparative Pathway, Proteome Comparison, and now **Synteny Graph**, **Bacterial Genome Tree** and **Viral Genome Tree** (genome group, aligned FASTA and unaligned FASTA share one arrow; the two tree parameter boxes became one). Meta-CATS and Expression Import were reordered and resized to match. Comprehensive Genome Analysis and Genome Annotation keep their own layout.

-  **A softer look on every service form.** All 38 forms under Services have rounded boxes and fields, one label style (Title Case), clearer headings, more room between rows, primary and secondary Submit / Reset buttons and rounded checkboxes. Field names, validation and what is submitted are unchanged. The search pages (Genome Search, Influenza Search and so on) keep their current look.

-  **Genome pickers share one label, “Select a Genome”**, across the services (it was “Genome”, “Select genome”, “Individual Genomes” and others). Hovering the **?** beside Selected Genomes explains that genomes and groups are added with the arrow and removed with the **x**.

-  **Comprehensive Genome Analysis and Genome Annotation can predict the organism.** They now use the Similar Genome Finder to suggest the organism for the genome you supply; the “organism mismatch” setting is replaced by the taxonomy’s own source.

-  **Fixed: read libraries leaked between job submissions.** In RNA-Seq, Fastq Utilities and Variation, libraries from an earlier job could be included in a later one — sometimes the same library two or three times — including across different services in the same browser tab. Reported as BVBRC-4176.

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

Typed search text is now sent exactly as written. Before, several boxes deleted or mangled punctuation, and some returned an error.

-  **Global search keeps apostrophes and hyphens, and accepts ``!`` and ``?``.** ``Bird's-foot Trefoil`` was searched as ``Birds`` and ``foot`` and ``Trefoil`` and found nothing; it now finds 370 genomes. ``Cote d'Ivoire`` finds the phrase. ``K-12`` kept its dash only as two separate words; typed with its dash it is now searched as the phrase “K-12” (1,138 genomes, against 36,190 for K and 12 anywhere). ``a*b!c`` returned an error and now works.
-  **Search form free-text boxes no longer delete ``( ) . * | [ ]``.** ``Enoyl-CoA hydratase (EC   4.2.1.17)`` used to be searched as ``Enoyl-CoA hydratase EC 42117``, and the Genome Name box could not find its own example, ``Influenza A virus (A/Shanghai/02/2013(H7N9))``. Words are still matched in any order; each is now sent intact. Typed Genome ID and BRC ID boxes and the host and country boxes are fixed the same way: a stray apostrophe or parenthesis in an ID box used to match every record, or return an error.
-  **Clicking a filter value that contains an apostrophe or parentheses works.** For example host “Chilean Bird’s-foot Trefoil” on a taxon’s Genomes tab. Old bookmarks with an apostrophe in the filter work again too.
-  **Genome length range in five search forms** (Antibiotics, Features, Sequences, Proteins and Transcriptomic Experiments) returned an error because of a misspelled operator; fixed.
-  **Subsystem Search’s Subsystem Role box and Protein Structure Search’s Description box returned an error for any text** because they searched a field their collection does not have. Both work now. Subsystem Role still needs the whole role name, exactly, for example ``Shikimate kinase I (EC   2.7.1.71)``; Description matches words in the structure title.
-  **Type-ahead boxes keep their wildcards.** Typing in the genome name, taxon, PDB id and user pickers still matches partial text; the typed text is now encoded safely, so punctuation does not break the lookup.
-  **From / To filters say “at least” and “at most”.** No visible change today; it keeps every date and number range correct when the data service fixes its range operators.

Outbreak page improvements
--------------------------

-  **H5N1:** map popups display host counts; selecting a host opens the Genomes tab filtered by host and location.
-  **Mpox and Measles:** selecting a clade (Mpox) or subclade (Measles) in a map popup opens the corresponding filtered genome results.

Phones and small screens
------------------------

The site is now usable on a phone, in portrait and in landscape.

-  **Portrait:** data tables keep readable column widths and **scroll sideways** instead of squeezing every column to a sliver. Overview pages and their tab strip scroll sideways too, so the tabs past the fifth can be reached.
-  **Landscape:** the header, path, toolbar and footer are compacted so data rows are visible. The taxon or feature path (a feature can sit under eight levels of taxonomy) is a single line you can scroll, opened at the current item.
-  **The green action bar starts collapsed to a narrow handle** on a phone; tap the arrow to open it. On a phone the detail panel starts hidden and the handle is the only hide control.
-  Workspace pages wrap their header and give the file list room for its Name column.

Reliability and performance
---------------------------

-  **The site backs off and retries when the data API is busy** (opt-in, see below), waiting the interval the server asks for and showing a notice while it waits, instead of failing the request. A request the server turns away is reported as such rather than drawn as an empty table, so a busy moment does not look like missing data.
-  A query matching too many genomes to process returns an explanatory message suggesting a narrower filter, instead of an error or an empty table.
-  Dependency updates across ten transitive packages; the test suite also runs on Node 24 ahead of the production upgrade.

Opt-in features (off until a deployment enables them)
-----------------------------------------------------

None of these change the site until the matching setting is switched on. See *Notes for deployment*.

-  **Infinite-scrolling data tables.** Instead of numbered pages, the list tables load more rows as you scroll, show the position and how many rows are loaded (“Rows 4,201–4,224 of 17,094,027 · 4,400 loaded”), show a busy indicator while rows are on the way, and stay quick at any depth (a cursor page costs about the same at any row; an offset page at row 2,000,000 took about 19 seconds).

-  **Row numbers** in the list tables, in a narrow “#” column.

-  **Site banners** from configuration, with optional start and end times, so a maintenance notice needs no code change.

-  **Home Screen app mode** for phones: with it on, “Add to Home Screen” opens BV-BRC without the browser’s address and tab bars, with its own Back button, a Refresh item in the menu and padding for the notch and home bar. The icon label is configurable (for example “BV-BRC Alpha”).

-  Infinite-scrolling tables also correct the loaded-row display for very small result sets.

Internal appendix: deployment and release readiness
---------------------------------------------------

These do not affect users directly but matter when promoting this release.

**Data change.** This release goes with the reannotated, merged viral genome data served by the data API (beta and alpha already serve it; production does not yet). The site changes in this release — segment filters, segmented genome groups in Genome Tree and MSA, Edit Search — are written for it. Confirm the order of the two: what the website does with the old data, and what the new data does with the old website, when only one of them is promoted. Several open questions about the old per-segment records and existing genome groups are listed in ``NOTE-viral-data-reannotation.md``.

**Merge status.** A trial merge of ``master`` into ``alpha`` conflicts in four files: ``package.json``, ``package-lock.json``, ``jest.config.json`` (version numbers and test roots) and ``public/js/p3/widget/app/templates/PhylogeneticTree.html``. In the template, master has the Codon Tree DNA / Protein / Both choice and alpha has the same choice inside the reworked Selected Genomes layout: **keep alpha’s file** (it contains ``sequence_type``). Keep alpha’s ``jest.config.json`` (it already includes ``public/js/p3/store``). The only commit on master with a change alpha lacks is the automated “Hotfix v3.59.14” version bump, which should not be carried across; the Codon Tree change (#1503) is already in alpha, so merging does not revert it.

**Express 5.** The web server moves from Express 4 to **Express 5** (``^5.3.0``) with the route-pattern changes it needs, and a startup fix for a configured ``queryLogDir`` with an absolute ``dataServiceURL``. A new test boots the real app and walks every route kind, so a bad route pattern fails in CI, but this is the largest non-visual change: **restart and smoke-test the deployed site** (login, workspace, job submit, outbreak pages, downloads). Node 22 or newer, as before.

**Data API.** The search fixes send strictly encoded values (quoted, with ``( ) ' ! * &`` percent-encoded). They are correct against the current alpha API (``/capabilities`` reports ``rql_strict_values``). Against an API without that support, values containing those characters are handled wrongly however they are encoded, so **promote the website and the API together**. The “at least / at most” change uses ``between()`` and is correct before and after the API’s range-operator fix. The wizard’s **File name** takes effect for server-side downloads only with the matching API change (``http_filename``); Copy curl and client-side saves use it now.

**Other dependency and tooling changes.** nodemailer 9 → 10.6.4 (checked with a mail-transport test script); a sweep of in-range security updates; an unused ``minimatch`` dependency removed. The client side of the download bundler is removed (nothing reached it; the API’s ``/bundle/`` endpoint is removed in a companion change). ``buildClient.sh`` takes ``--skip-auspice`` (or ``SKIP_AUSPICE=1``) to skip the slow Nextstrain viewer build; a first build on a host, or any build after an ``auspice`` upgrade, needs the full build.

**New configuration, all defaulting to off or empty** (``p3-web.conf``, effective on restart):

+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| setting                                     | default                    | effect                                                                                                                                                                                                  |
+=============================================+============================+=========================================================================================================================================================================================================+
| ``enableThrottleRetry``                     | ``false``                  | 429/503 backoff and busy notice. The data API runs with admission control disabled because clients did not implement this contract; this is what allows it to be enabled. Soak on one deployment first. |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``useCursorPaging``                         | ``false``                  | cursor-paged infinite scroll in the list tables                                                                                                                                                         |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``cursorFirstPageRows``, ``cursorPageRows`` | ``200``, ``200``           | rows per request (25–5000). Joined (non-genome) tables cost about the same at 200 or 1,000 rows, so a larger ``cursorPageRows`` means fewer waits                                                       |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``showRowNumbers``                          | ``false``                  | “#” column in the list tables                                                                                                                                                                           |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``siteBanner``                              | ``null``                   | banner text/object/array, with optional ``level``, ``dismissible``, ``start``, ``end``                                                                                                                  |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``featuredPublicFolders``                   | the BV-BRC Workshop folder | public folders offered to signed-out visitors and in the menu; ``[]`` shows none                                                                                                                        |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``fastaFormatPresetsPath``                  | ``''``                     | workspace folder holding FASTA header presets; empty means no presets                                                                                                                                   |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``enableStandaloneApp``                     | ``false``                  | Home Screen manifest, iOS tags, Back/Refresh and safe-area padding                                                                                                                                      |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| ``standaloneAppName``                       | ``null`` (“BV-BRC”)        | label under the Home Screen icon, e.g. ``"BV-BRC Alpha"``                                                                                                                                               |
+---------------------------------------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

-  With ``enableStandaloneApp`` off, the page keeps the old ``public/manifest.json``, whose names still say “PATRIC”. Turning it on serves a generated ``/manifest.webmanifest``. A phone caches the icon’s name when it is added, so an existing icon must be removed and re-added after a change. Real-device testing of the standalone mode is partial (see ``PLAN-phone-standalone-app.md``); keep it off in production until the sign-in and download checks listed there are done.
-  ``useCursorPaging`` exists because the production proxy blocks deep offsets sent in the query string and offset paging slows with depth. It has been exercised against alpha only; check it against the production proxy before enabling it there.
-  Copilot requires the matching Copilot API gateway and orchestrator. Older gateways do not serve the routes this frontend calls.
-  The **Protein-Protein Interface** prediction service (``PPI``) exists in this release’s code, but it has no menu entry: the entry was removed from the menus together with Protein Stability Prediction. Decide whether it is meant to be hidden before announcing it.
-  Signed-out workspace browsing relies on the Workspace service allowing anonymous ``ls``, ``get`` and download-URL calls on public paths, which it does today. The same service still returns a public folder’s full share list, **including users’ email addresses**, to an anonymous ``list_permissions`` call. The website never makes that call when signed out, but the service should be changed; this is a separate fix in the Workspace repo.
-  **Not browser-checked in this release:** the type-ahead wildcard change was checked against the alpha API but not in the signed-in UI; the organism prediction in Comprehensive Genome Analysis and Genome Annotation, and the layout of each of the 34 restyled service forms, are as described by their authors and were not re-verified here.

Contributors
------------

Clark Cucinell, Robert Olson, Nicole Bowers, Mehmet O. Kuscuoglu, Andrew Warren, Chris Escobar, Andreas Wilke, and J. Sheriff.

*55 point releases · 688 commits · 2026-02-28 to 2026-12-11*

Internal appendix: validation scope
-----------------------------------

The alpha 3.60.55 versus beta 3.60.33 checklist describes expected behavior, not completed testing. Before production promotion, verify search punctuation and range filters, overlapping group downloads and Copy curl, job submission and reruns across services, public workspace access with and without authentication, mobile portrait and landscape layouts, outbreak filters, and login/logout and file operations after the Express upgrade. Test optional features only where enabled. Standalone app sign-in, downloads and external links remain to be checked on real devices. Report page URL, input or action, expected and observed behavior, browser/version, screenshot and exact error text. Example result counts are from December 11, 2026 and may change.

**Sources:** BV-BRC 3.60 release notes (December 11, 2026) and alpha 3.60.55 vs beta 3.60.33 testing checklist supplied for consolidation.
