September 2000

**** README File for CAM350 Version 6.0 ****
             **** BUILD 153 ****

     (Latest changes occur at the front of each list.)


SPECIFIC ISSUES:

---------------------

IMPORT

Area Affected: Import | CAD | PADS PowerPCB
Symptom: Was incorrectly cropping decal names over
15 characters in length, resulting in files not
being imported.
Fixed in build # 153

Area Affected: Import | Autoimport
Symptom:  Certain PDF files were causing a crash if
located in the same directory as the gerber files being 
autoimported.
Fixed in build # 153

Area Affected: Import | CAD | PADS PowerPCB
Symptom: We now fully support PADS PowerPCB ver. 3.5.1
Fixed in build # 153

---------------------

EXPORT

Area Affected: Export | Netlist
Symptom: IPC-D-356a was incorrectly exporting a 'Y'
character for round apertures in the 378 records.
Fixed in build # 153

Area Affected: Export | CAD Data | TangoPRO
Symptom: Export was not including some wires which
were in the design.
Fixed in build # 153


---------------------

NC FUNCTIONALITY CHANGES

Area Affected: Export | Mill 
Symptom:  Export of mill data containing I,J arcs
could be incorrect, depending on the step & repeat
order of the file.
Fixed in build # 153

---------------------

UTILITIES

Area Affected: Utilities | Quick Part
Symptom: When searching for parts to convert, command
was missing some pins which were below the set tolerance size.
Fixed in build # 153




             **** BUILD 148 ****


---------------------

IMPORT

Area Affected: Import | CAD
Symptom: Import of rotated rectangular apertures was
improved to create a rotated aperture in Cam350, not
a custom aperture.
Fixed in build # 148

---------------------

EXPORT

Area Affected: Export | Netlist | IPC-D-356a
Symptom: Output was improved to provide accurate
information regarding vias.
Fixed in build # 148

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | Part to Part Spacing
Symptom: Improvements were made to the accuracy of 
this command, when used on GenCAD designs.
Fixed in build # 148



             **** BUILD 147 ****

---------------------

NC FUNCTIONALITY CHANGES

Area Affected: Export | Mill | Sieb & Meyer
Symptom: When milled slots were exported, G01 
command wasn't being issued, causing a mill machine
error.
Fixed in build # 147

Area Affected: Export | Drill
Symptom: G93 value (if set using File | Setup | Drill
| Excellon) was not being exported.
Fixed in build # 147

Area Affected: Export | Drill & Mill
Symptom: False error message was displayed if user
exported a drill or mill layer (with "Include Drills"
checked) and the layer had no drills in it.
Fixed in build # 147

---------------------

UTILITIES

Area Affected: Utilities | Draw to Flash | Automatic
Symptom: Using a Tolerance setting of 0 was failing to 
exclude some existing flashes from the conversion.
Fixed in build # 147

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | DRC | Annular Ring
Symptom: Drill-pad check - if the pad-mask check wasn't
selected too, the dialog would not allow user to select a pad
layer to check.
Fixed in build # 147

Area Affected: Analysis | Starved Thermals
Symptom: Was overlooking pads on component pins which 
could lead to thermal starvation.
Fixed in build # 147

Area Affected: Analysis | DRC
Symptom: DRC Error Control Panel was enhanced to display 
only 1) those layers which contain the current error and
2) the active layer (if different from error layers).
Fixed in build # 147

Area Affected: Analysis | Negative Plane Thermal Conflicts
Symptom: To improve readability of error report, the padstack
number is now clearly labeled "Padstack" in the report.
Fixed in build # 147

---------------------

MACROS

Area Affected: NC Editor | Macro Commands
Symptom: Macro command for Edit | Change | Explode | NC Data |
Step & Repeat (nc_change_explode_SR@) could not be recorded or
used in a macro.
Fixed in build # 147



             **** BUILD 145 ****


IMPORT

Area Affected: Import | Gerber | 274X
Symptom: Import was misinterpreting arcs which had start
and end points that were very close together, but not
equidistant from the center of the arc.
Fixed in build # 145

Area Affected: Import | Gerber | Barco
Symptom: Was improperly handling custom apertures which
contained lines using square apertures.
Fixed in build # 145

---------------------

EXPORT

Area Affected: Export | Netlist | IPC-D-356a
Symptom: Now exports solder mask information with the netlist.
Fixed in build # 145

Area Affected: Export | CAD Data | PADS
Symptom: Export of polygons was not being handled properly:
O width hatched fill patterns were resulting.
Fixed in build # 145

Area Affected: Export | CAD Data | PADS
Symptom: Padstacks with thermals were not being exported properly.
Fixed in build # 145

---------------------

UTILITIES

Area Affected: Utilities | DRC | Annular Ring
 Drill w/o Pad to Track
Symptom: Enhancement: layer number now appears in the
drop-down selection box, in addition to the layername.
Fixed in build # 145

Area Affected: Utilities | DRC | Special Checks |
 Drill w/o Pad to Track
Symptom: Enhancements made to this DRC check:
1) layer selection box now defaults to layers which are ON
2) now displays the layernumber in the selection drop-down
3) drop-down has been increased in width to improve
   layername reading
4) command has been renamed "Drills (w/o Pads) to Track".
Fixed in build # 145

Area Affected: Utilities | DRC | Special Checks |
 Drill w/o Pad to Track
Symptom: Pads in padstacks and vias were being ignored when
determining if a drill was legitimately contained in a pad.
Fixed in build # 145

Area Affected: Utilities | Netlist Extract
Symptom: Was causing padstacks to be created for unplated
drills, as well as legitimate through holes.
Fixed in build # 145


             **** BUILD 140 ***

---------------------

IMPORT

Area Affected: Import | CAD | GenCAD
Symptom: Was hanging on import of designs containing
the pad type UNKNOWN.
Fixed in build # 140

Area Affected: Import | CAD | GenCAD
Symptom: The POLYGON pad type was being imported 
incorrectly if the arc was backwards.
Fixed in build # 140

Area Affected: Import | CAD | PADS
Symptom: Certain types of pads were being mirrored and
rotated incorrectly on import.
Fixed in build # 140

Area Affected: Import | DXF
Symptom: Multi-line text wrapping was incorrect, causing 
words which were longer than the given line width to
break in mid-word, rather than after the complete word. 
Fixed in build # 140

Area Affected: Import | DXF
Symptom: When importing designs with multi-line text,
import was not properly handling characters which were
wider than the allocated line length, causing a crash.
Fixed in build # 140

---------------------

NC FUNCTIONALITY CHANGES

Area Affected: NC Editor | Edit | Copy & Move
Symptom: Copying or moving drill hits to a new layer
was causing them to lose their step & repeated status.
Fixed in build # 140

Area Affected: Import | Drill | Sieb & Meyer
Symptom: Default import settings for Sieb & Meyer formats
were changed to reflect correct defaults: 3,2 for S&M 1000
and 3,3 for S&M 3000. 
Fixed in build # 140

Area Affected: Export | Drill | Sieb & Meyer
Symptom: Export was assigning decimal points to Sieb &
Meyer 1000 format export, which is incorrect - only
Sieb & Meyer 3000 accepts these.
Fixed in build # 140

Area Affected: NC Editor | Edit | Change | Add Vertex at 
	Intersection
Symptom: Command was not functioning properly.
Fixed in build # 140

Area Affected: Export | Mill | Excellon
Symptom: 360 degree arcs were being exported as single points,
due to an incorrect handling of arcs greater than 180 degrees.
Fixed in build # 140

Area Affected: Export | Mill
Symptom: At times, commands in the NC Editor would introduce
short segments into a mill path. If the path was compensated,
this would cause problems at the mill machine.
Fixed in build # 140

Area Affected: NC Editor | Gerber to Mill
Symptom: Arcs which had a very flat curve were causing a
crash to occur, due to issues with segmenting the data.
Fixed in build # 140

---------------------

UTILITIES

Area Affected: Utilities | Polygon Conversion | Draw to Raster Polygon
Symptom: Was omitting voids due to the presence of certain
types of arcs in the converted data.
Fixed in build # 140

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | Find Solder Bridges
Symptom: Solder bridge fixing was not fixing all instances
of solder bridging it encountered.
Fixed in build # 140

Area Affected: Analysis | Find Solder Bridges
Symptom: The fixing of solder bridges would crash in 
some cases.
Fixed in build # 140

Area Affected: Analysis | Part to Part Spacing
Symptom: NEW FEATURE - allows user to check the spacing 
between parts in a design, comparing two part footprints
together (or all part footprints) for outline to outline,
pad to pad, outline to pad, and pad to outline spacing.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Analysis | Silk to Solder Spacing
Symptom: NEW FEATURE - allows user to check the spacing 
clearance between silkscreen data and solder mask openings,
to prevent plating problems from occurring.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Analysis | Solder Mask to Trace Spacing
Symptom: NEW FEATURE - allows user to check the spacing 
clearance between solder mask data and electrical layer
data elements, to prevent overplating issues.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Analysis | Find Solder Bridges
Symptom: Check was not turning on the layers it was
testing, and was thus providing no visual feedback if the
user had not turned on those layers.
Fixed in build # 140

---------------------

MISCELLANEOUS

Area Affected: Info | Find | Part to Part Spacing
Symptom: NEW FEATURE - brings up interactive control
panel to allow user to see errors found by this new
feature.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Info | Find | Silk to Solder Spacing
Symptom: NEW FEATURE - brings up interactive control
panel to allow user to see errors found by this new
feature.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Info | Find | Solder Mask to Trace Spacing
Symptom: NEW FEATURE - brings up interactive control
panel to allow user to see errors found by this new
feature.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Info | Report | Part to Part Spacing
Symptom: NEW FEATURE - allows user to review errors found
by new Part to Part Spacing Feature.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Info | Report | Silk to Solder Spacing
Symptom: NEW FEATURE - allows user to review errors found
by new Silk to Solder Spacing Feature.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Info | Report | Solder Mask to Trace Spacing
Symptom: NEW FEATURE - allows user to review errors found
by new Solder Mask to Trace Spacing Feature.
(see Help Menu for further information)
Fixed in build # 140

Area Affected: Edit | Change | Update Part Pins
Symptom: NEW FEATURE - allows user to update the pin order
on existing parts, using either a specific part's pin sequence,
or the footprint's pin sequence.
	(see Help Menu for further information)
Fixed in build # 140


             **** BUILD 131 ****

---------------------

IMPORT

Area Affected: Import | CAD Data | Zuken-Redac
Symptom: Zuken-Redac was updated with new changes from Redac.
Fixed in build # 131

Area Affected: Import | CAD Data | Mentor
Symptom: Importing of certain Mentor Board Station designs
was causing a crash.
Fixed in build # 131

Area Affected: Import | Gerber | Barco
Symptom: Import was drawing custom apertures containing
square or rectangular shapes incorrectly.
Fixed in build # 131


---------------------

EXPORT

Area Affected: Export | CAD Data | GenCad
Symptom: Is now using footprint names properly when
exporting.
Fixed in build # 131

---------------------

NC FUNCTIONALITY CHANGES

Area Affected: NC Editor
Symptom: Several minor, and very specific, issues have been
repaired in the NC Editor since the last build release.
Fixed in build # 131

Area Affected: NC Editor | Add | Mill Tabs
Symptom: If a user added a mill tab to one mill path, and 
attempted to add a tab to another overlapping mill path at
the same location, the command would not allow insertion
because the 1st path would always be selected; the add 
would be rejected since a tab already exists on that path 
at that location.
Fixed in build # 131

Area Affected: NC Editor | Add | Mill Path
Symptom: When adding a mill path and switching between line
and arc segments, the graphical representation of the 
incomplete path was displaying incorrectly.
Fixed in build # 131

Area Affected: Edit | Change | Mill Path | Fillet
Symptom: On certain mill paths, filleting the path results
in circles, not fillets, appearing on the corners. In other 
instances, the fillet could not be added. 
Fixed in build # 131

Area Affected: Tables | NC Tools
Symptom: When trying to select a CAP from an external library to
assign to a drill tool (for legend purposes), no caps show on the dialog.
Fixed in build # 131

Area Affected: Import | Drill | Sieb & Meyer
Symptom: Enhancement to Sieb & Meyer import to allow user to 
set Digits, Zero Suppression, or Units on import.
Fixed in build # 131

Area Affected: Import | Drill | Sieb & Meyer
Symptom: Cam350 now properly recognizes the Sieb & Meyer 
corner round-off command, 'Dx'.
Fixed in build # 131

Area Affected: Export | Mill | Sieb & Meyer
Symptom: When exporting files containing step & repeat milled
circles, the first milled circle in the design was not 
replicated in the step & repeated data.
Fixed in build # 131

Area Affected: Import | Drill & Mill
Symptom: Tool mapping was not occurring properly if a mill and
a drill file were manually imported to the same layer.
Fixed in build # 131

Area Affected: NC Editor | Utilities | Sort Drill Hits
Symptom: Was not sorting drill paths. 
Fixed in build # 131

Area Affected: Export | Drill
Symptom: Added enhancement to allow user to leave redundant 
drills hits when exporting drill files (as in 5.0). User must
edit cam350.ini file and set "Delete_Redundant_Drill_Hits"
to "YES".
Fixed in build # 131

Area Affected: Export | Mill | Sieb & Meyer
Symptom: Enhancement added to warn user if the tool table
assigned to the layer being exported has a compensation index
table assigned to it, since the Sieb & Meyer format
doesn't support them.
Fixed in build # 131

Area Affected: Import | Mill
Symptom: Import was misreading files with X & Y coordinates with no
accompanying values - user's machine assumes presence of 0 value, while
we assumed coordinate was modal from previous value. 
Fixed in build # 131

Area Affected: Info | Report | NC Tool
Symptom: Was not reporting all tools in design, due to inability to
recognize tools in merged pcbs.
Fixed in build # 131

Area Affected: Export | Mill
Symptom: Paths containing segments with the same start and
end point were collapsing to a single point on export.
Fixed in build # 131

Area Affected: Export | Gerber
Symptom: Enhancement to allow user to export NC Data as gerber data.
Fixed in build # 131

Area Affected: Export | DXF
Symptom: Added an enhancement to export NC Data to DXF, along with
normal data.
Fixed in build # 131

---------------------

UTILITIES

Area Affected: Utilities | Quickpart
Symptom: Was not finding inline part pins. 
Fixed in build # 131


---------------------

ANALYSIS TOOLS

Area Affected: Analysis | DRC | Drill to Track
Symptom: Numerous false errors were being reported, due to inability
to filter out drills in pads which were termination points for traces.
Fixed in build # 131

Area Affected: Analysis | Find Starved Thermals
Symptom: Some CAP starved thermals weren't being detected because the
negative spoke bars were slightly too short, leaving slivers in
the spoke gaps.
Fixed in build # 131

---------------------

MACROS

Area Affected: Macro Commands
Symptom: To improve macro writing capabilities regarding tool tables,
new queries were added to the macro language to allow users to query
the highest tool ID number of NC tools. However, the tool REF number
will still be the handle with which to perform actions on NC tools.
Fixed in build # 131

Area Affected: Macro Commands
Symptom: Enhancement to add database queries to find the # of plated
or unplated drill hits a tool makes: commands are lyrdrillcount_plated!,
lyrdrillcount_unplated!, dbq_drillcount_plated!, and
dbq_drillcount_unplated!
Fixed in build # 131

---------------------

MISCELLANEOUS

Area Affected: View | Zoom
Symptom: When zooming in on step & repeat databases using the 'F' key,
step & repeat data was disappearing from view. This bug has been
corrected for Windows NT & Windows 2000 (Windows 95/98 fix is
still pending).
Fixed in build # 131

Area Affected: Edit | Move
Symptom: When attempting to move a group of drill hits, selected
using a window or the 'Select All' button, during the "selection 
source point" step of the command, snapping was disabled despite the 
cursor indication.
Fixed in build # 131

Area Affected: Edit | Change | Explode | Custom
Symptom: When exploding a custom aperture containing lines with no
endcaps, endcaps were incorrectly added to the lines. 
Fixed in build # 131

Area Affected: Edit | Change | Dcode
Symptom: Command will inadvertently change the dcode of naked
padstacks if a database is loaded which contains naked padstacks. 
Fixed in build # 131


             **** BUILD 127 ****

---------------------

IMPORT

Area Affected: Import | CAD Data | Zuken-Redac
Symptom: Zuken-Redac was updated with new changes from Redac.
Fixed in build # 125

Area Affected: Import | CAD Data | Accel EDA
Symptom: Was not treating rotated thermals as thermals, so they 
were not replaced with round clearances as required.
Fixed in build # 125

Area Affected: Import | CAD Data | Mentor
Symptom: Mentor import was missing some traces.
Fixed in build # 125

---------------------

EXPORT

Area Affected: Export | Gerber | 274X
Symptom: If Mirror option is selected, step & repeated data was 
exported incorrectly, causing data to plot incorrectly at 
photoplotter.
Fixed in build # 125

---------------------

NC FUNCTIONALITY CHANGES

Area Affected: NC Editor | Edit | All Commands
Symptom: All commands now allow the use of taskbar filter for data 
selection.
Fixed in build # 125

Area Affected: NC Editor Macros
Symptom: Incorrect error message was being issued if a script 
using NC Editor commands was executed in a product not enabled to 
use NC Editor (i.e. ViewStation: stated that the command was not 
available in the NC Editor, but should have said the command was 
not available in the product in question.
Fixed in build # 125

Area Affected: Edit | All Commands Using the Filter
Symptom: Due to user requests, the taskbar filter buttons for 
Drill and Mill are now checked ON by default.
Fixed in build # 125

Area Affected: NC Editor | Edit | All Vertex Commands
Symptom: Some vertices were not selectable because their export 
path was being displayed.
Fixed in build # 125

Area Affected: NC Editor | Edit | Move Vertex
Symptom: Placing vtx at a new location, then undoing and 
attempting to place at another location was causing a crash.
Fixed in build # 125

Area Affected: Export | Mill
Symptom: Enhancement added to assure it could export arcs with I & 
J instead of A.
Fixed in build # 125

Area Affected: NC Editor | Analysis | Check Mill & Check Drill
Symptom: If certain error messages appeared on screen ('No 
compensated mill paths on any layer to analyze!' or 'No drill hits 
on any layer to analyze!'), if user selected OK, Cam350 window 
would place itself behind any other open window on the desktop.
Fixed in build # 125

Area Affected: NC Editor | Analysis | Check Mill
Symptom: Enhancement added to allow user to fix mill path errors 
from the error control panel, when possible.
Fixed in build # 125

Area Affected: NC Editor | Utilities | Gerber to Mill
Symptom: Was creating paths with extremely short segments, 
resulting in problems when attempting to Export | Mill on those 
paths.
Fixed in build # 125

Area Affected: Export | Drill & Mill
Symptom: If a PCB contained stepped & repeated data, but the NC 
Data being exported was not step and repeated, the NC Data was 
being offset on export.
Fixed in build # 125

Area Affected: NC Editor | Edit | Copy | Select All
Symptom: On Windows 95/98, using this command to copy all drill 
hits from one NC layer to another caused a crash.
Fixed in build # 125

Area Affected: Export & Import | Mill
Symptom: If the mill layer was a one-up, in a design with 
step & repeated data, exporting and re-importing the mill data
caused it to be offset from the other layers.
Fixed in build # 125

Area Affected: Import | Mill
Symptom: Step & Repeated drill hits on mill layers were not being 
imported.
Fixed in build # 125

Area Affected: NC Editor | Utilities | Gerber to Mill
Symptom: Was not properly converting sectorized arcs to true arcs.
Fixed in build # 125

Area Affected: Export | Drill & Mill | Sieb & Meyer
Symptom: Export did not properly reset the machine 
before starting a pattern definition.
Fixed in build # 125

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | DRC
Symptom: When creating a new layer for DRC errors, drills were not 
being shown on new layer. 
Fixed in build # 125

Area Affected: Analysis | DRC
Symptom: DRC Outline checks sometimes failed when there were arcs 
in the border. 
Fixed in build # 125

Area Affected: Analysis | Solder Bridges
Symptom: If command was cancelled, it still tied up some available 
memory.
Fixed in build # 125

---------------------

MACROS

Area Affected: Product Macros
Symptom: Updated drl_lgnd.scr to use the revamped drilllegend! query; it 
will now display any aperture assigned to a drill in the tool legend box.
Fixed in build # 125

Area Affected: Product Macros
Symptom: New macro, pads_drill.scr, will translate PADS drill report 
files (.rep) into usable tools in an NC Tool Table
Fixed in build # 125

Area Affected: Macro Commands
Symptom: If toolbars were disabled by a script, they were not 
available for selection when using the Suspend command.
Fixed in build # 125

---------------------

MISCELLANEOUS

Area Affected: Edit | Line Change | Segments to Arcs
Symptom: Segmented arcs with 4 or fewer segments were not being 
converted to arcs.
Fixed in build # 125

Area Affected: View | Redraw
Symptom: When user zoomed in on data, redraw was causing a freeze 
or crash when redrawing line segments drawn with rectangular 
apertures.
Fixed in build # 125

Area Affected: Edit | Change | Explode | Customs
Symptom: Exploding some customs would result in small slivers 
being created.
Fixed in build # 125

Area Affected: Edit | Line Change | Segments to Arcs
Symptom: Segmented circles were not being converted properly: some 
segments were left unconverted.
Fixed in build # 125


             **** BUILD 117 ****
IMPORT

Area Affected: Import | CAD Data | Tango PRO
Symptom: Component pins were being placed in the wrong location 
when some files with overridden components were imported.
Fixed in build # 117

Area Affected: Import | CAD Data | ACCEL EDA
Symptom: Import was missing polygons in padstacks on certain databases.
Fixed in build # 117

Area Affected: Import| Autoimport
Symptom: Was not recognizing some files as Barco, due to 
misinterpretation of file attributes. 
Fixed in build # 117

Area Affected: Import | DXF
Symptom: Improvements were made to the import of Autocad 14 files, 
including better handling text, polyline segments, closed 
polylines, etc. 
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: To speed up autoimport, added switches to cam350.ini file 
to allow user to select which file types he doesn't want scanned. 
To see the available controls, run Autoimport on some sample 
files, close the application and look in the cam350.ini file.
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: When importing multiple gerber files with multiple 
apertures tables, if each file contained a used, but undefined, 
aperture, a warning message and the aperture table would appear 
after importing each file. Now the Autoimporter will wait until 
all files are done importing before displaying a single message 
and the aperture table.
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: In a directory of mixed 274X and 274D files, if the 274X 
files mapped apertures to new locations in the aperture table, any 
remaining 274D files would import with their apertures mapped to 
the new locations.
Fixed in build # 117

Area Affected: Import | Netlist | IPC356
Symptom: Import was not handling net names of exactly 14 
characters correctly, resulting in a crash.
Fixed in build # 117

Area Affected: Import | Barco
Symptom: Some Barco files weren't being imported if the file 
consisted of one block and a flash of that block.
Fixed in build # 117

Area Affected: Import | Gerber | 274X
Symptom: 0 size apertures in files were being overwritten by 
subsequent files which contained the same aperture number, but 
with a defined size.
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: If a small database was located far from the origin, 
program erroneously loaded it as a much larger scale database.
Fixed in build # 117

Area Affected: Import | CAD Data | PADS
Symptom: If the angle of an arc was less than 180 degrees, data 
was imported incorrectly.
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: If a mixed directory of gerber and DXF files is loaded, 
if the user deselects one of the gerber layers after import, a 
crash resulted.
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: When importing multiple aperture files, the aperture 
match up dialog displayed gerber files which had not been selected 
for import by the user during the previous dialog.
Fixed in build # 117

Area Affected: Import | Gerber | Fire 9xxx
Symptom: Import was mis-assigning imported subfigures to layers if 
the subfigures files all used the same aperture number.
Fixed in build # 117

---------------------         

EXPORT

Area Affected: Export | Gerber
Symptom: ViewStation, with optional DXF interface, was not 
authorized to export gerber files.
Fixed in build # 117

Area Affected: Export | CAD | GenCad
Symptom: Was truncating device names during export.
Fixed in build # 117

Area Affected: Export | CAD | GenCad
Symptom: Pads in nets were being dropped during export.
Fixed in build # 117

Area Affected: Export | Gerber
Symptom: Defaulted text to right justification.
Fixed in build # 117

---------------------

NC FUNCTIONALITY CHANGES

Area Affected: NC Editor | Edit | Copy
Symptom: Object snap was not working in Copy mode.
Fixed in build # 117

Area Affected: Edit | Move & Copy
Symptom: If the same NC Tool Table was assigned to two NC layers, 
Moving or Copying a drill hit from one NC layer to another NC 
layer was erroneously changing the tool's reference number in the 
table.
Fixed in build # 117

Area Affected: Export | Mill
Symptom: Circles were incorrectly being exported as modal.
Fixed in build # 117

Area Affected: Export | Drill
Symptom: Export now deletes duplicate drill hits when outputting 
the file.
Fixed in build # 117

Area Affected: Edit | Delete
Symptom: Using the 'Drill' selection on the delete filter, 
selecting one set of drills and then another set which overlaps 
the first set, and then hitting okay, would cause the application 
to crash.
Fixed in build # 117

Area Affected: Edit | Mirror
Symptom: Now issues warning message if user attempts to mirror 
drilled text (illegal in Excellon).
Fixed in build # 117

Area Affected: Import | Drill
Symptom: Was missing step & repeat commands in Excellon data.
Fixed in build # 117

Area Affected: NC Editor | Edit | Change | Mill Path | Segments to 
Arcs
Symptom: Selecting a mill path using this command, and then 
attempting to use Edit Menu commands on the same path was not 
possible.
Fixed in build # 117

Area Affected: Export | Drill
Symptom: When exporting used drill data with a tool definition 
file, tools which were included in the definition file no x and y 
data was exported, resulting in a correct drill file header, but 
no hits.
Fixed in build # 117

Area Affected: NC Editor | Tables | Define Mill Tabs
Symptom: Manual tab size entries weren't being retained if the 
user made changes to other fields in the dialog.
Fixed in build # 117

Area Affected: Tables | NC Tools
Symptom: Setting a used tool's reference number to 0 resulted in 
deletion of the tool with no warning message.
Fixed in build # 117

Area Affected: Tables | NC Tools
Symptom: Scrollbar in a drill table was disappearing if user 
switched to a mill table with no scroll bar, and back.
Fixed in build # 117

Area Affected: NC Editor | Utilities | Gerber to Mill
Symptom: Improvements were made in function to restrict auto-
correction to non-self-intersecting paths only.
Fixed in build # 117

Area Affected: NC Editor | Analysis | Check Mill
Symptom: In certain cases mill tabs were flagged as errors, but 
no information was given in the pull down menu.
Fixed in build # 117

Area Affected: NC Editor | Edit | Change | Mill Path | 
Plunge/Extract Point
Symptom: Commands now issues an error message if the user tries to 
run it on a non-NC Data layer.
Fixed in build # 117

Area Affected: NC Editor | Utilities | Gerber to Mill
Symptom: Function has been reworked to allow user to view the
path closely while determining the parameters.
Fixed in build # 117

Area Affected: Import | Autoimport
Symptom: User was unable to set import type to NC Data/Excellon 
and set the appropriate format settings for that type.
Fixed in build # 117

Area Affected: Tables | NC Tools
Symptom: Restored the macro database query drilllegend!, which 
allows the user to query the aperture shape assigned to a drill 
tool.
Fixed in build # 117

Area Affected: File | Save
Symptom: If a custom aperture was assigned to an NC Tool, the 
information was not being saved along with the rest of the Cam350 
database.
Fixed in build # 117

Area Affected: NC Editor | Edit Menu
Symptom: When an Edit command was selected, even if the user was 
viewing without compensation, an error message was displayed 
warning that compensation will be suppressed during the function.
Fixed in build # 117

---------------------

UTILITIES

Area Affected: Utilities | Data Optimization | Remove Covered Data
Symptom: On Windows 95 systems, selecting 'Remove flashes covered 
by graphic', windowing out the entire design, and running the 
function results in a crash. 
Fixed in build # 117

Area Affected: Utilities | Draw to Flash
Symptom: When using a mask layer as a template, the function was 
missing some SMT pads if the mask opening was too large, as well 
as incorrectly converting traces in large openings to pads.
Fixed in build # 117

Area Affected: Utilities | Data Optimization | Remove Covered Data
Symptom: In some databases, function was not working properly 
unless vector polygons were first converted to raster.
Fixed in build # 117

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | Copper Slivers
Symptom: Improved copper sliver function to eliminate finding of 
false slivers.
Fixed in build # 117

Area Affected: Analysis | Solder Bridges
Symptom: Function was ignoring pads which were part of component 
pins when performing the test.
Fixed in build # 117

Area Affected: Analysis | Solder Bridges
Symptom: Was limiting the layers available to check to those first 
loaded in the application. Subsequent databases 
Fixed in build # 117

---------------------

MACROS

Area Affected: Macro Commands
Symptom: Macro Autoimporting Fire9xxx files, which were 
accompanied by subfigures and linked files, resulted in an 
incomplete design being imported.
Fixed in build # 117

---------------------

MISCELLANEOUS

Area Affected: File | Save
Symptom: Devices were not being properly saved, due to incorrect 
header/trailer.
Fixed in build # 117

Area Affected: Edit | Line Change | Fillet
Symptom: Was not working properly when user selected multiple 
vertices of a single line, using individual select or select all.
Fixed in build # 117

Area Affected: Tables | GenCad Devices
Symptom: Entering data in all the fields (without choosing pins) 
then closing and reopening the Table, resulted in blank field 
entries.
Fixed in build # 117

Area Affected: Add | Polygon
Symptom: Adding a Draw Border, raster-filled polygon would cause a 
crash on Windows 95 systems.
Fixed in build # 117

Area Affected: Add | Circle
Symptom: With the sectorize setting selected, application was 
occasionally not adding the circle.
Fixed in build # 117

Area Affected: Help Menu
Symptom: Incorrect help pages were being displayed for 'Using 
Help', 'Upgrading' and 'Support' topics.
Fixed in build # 117


             **** BUILD 108 - 112 ****

IMPORT

Area Affected: Import | DXF
Symptom: DXF files with a polyline consisting of 2 semi-circles 
(forming a circle), caused the application to crash.
Fixed in build # 111


Area Affected: Import | CAD Data | ACCEL EDA
Symptom: Support ACCEL EDA 15.
Fixed in build # 108

Area Affected: Import | CAD Data | PADS
Symptom: Was creating multiple, individual thermal apertures for 
designs using thermal expansion.
Fixed in build # 108

---------------------         

NC FUNCTIONALITY CHANGES

Area Affected: Import | Drill and Mill
Symptom: Choosing incremented on the Import Drill/Mill was not 
working. 
Fixed in build # 111

Area Affected: Export | Cam350 V5 Database
Symptom: Drill legends were not being exported to V5 files. 
Fixed in build # 111

Area Affected: Import | Drill
Symptom: After the header, all lines in the file starting with '/' 
and ';' will be skipped. 
Fixed in build # 108

Area Affected: Import | Drill
Symptom: If a file was in Excellon 1 format, G81 was being treated 
as G81, instead of G05. 
Fixed in build # 108

Area Affected: Import | Drill
Symptom: The S parameter of a tool definition was being read 
incorrectly. 
Fixed in build # 108

Area Affected: Import | Drill
Symptom: Repeated Holes was missing one hole (i.e. the line 
R7XxxxYyyy was creating 6 holes, instead of 7). 
Fixed in build # 108

Area Affected: NC Editor
Symptom: When a mill path had the same plunge and extract points, 
the editor was not properly displaying the effect of compensation. 
Fixed in build # 108

Area Affected: Import | Drill & Mill
Symptom: Was not accepting tool definition data that was in the 
program body of the file. 
Fixed in build # 108

Area Affected: Analysis | Check Drill
Symptom: Added Autofix capability to Check Drill, especially for 
redundant drill hits (to avoid exporting them in drill files). 
Fixed in build # 108

Area Affected: Edit | Move
Symptom: Move Mill Tab was causing a crash in certain cases. 
Fixed in build # 108

Area Affected: Add | Mill Path
Symptom: When adding a new mill path to an existing path, the 
compensation (if any) of the existing path is applied to the new 
path. 
Fixed in build # 108

Area Affected: Mill
Symptom: Improved graphic representation of the plunge and extract 
points: a large + and a large 0 are employed now. 
Fixed in build # 108

Area Affected: NC Editor Macros
Symptom: Usage of Add Operator Message was not working properly in macros. 
Fixed in build # 108

---------------------

UTILITIES

Area Affected: Utilities | Build Part and Quick Part
Symptom: The inline pin indicator was not functional.
Fixed in build # 108

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | Compare Layers
Symptom: Now allows the user to specify the minimum size 
difference that will be considered an error when comparing layers. 
Fixed in build # 111

Area Affected: Analysis | DRC
Symptom: If the user ran Drill to Track check once, and ran a new 
DRC analysis, Drill to Track check was being performed again, even 
if user deselected it. 
Fixed in build # 111

Area Affected: Analysis | Copper Slivers
Symptom: Was non-functional on composites.
Fixed in build # 108

Area Affected: Analysis | Net Check
Symptom: Was finding shorts on positive internal layers, for 
Padstacks, with no associated pads, which were near an arc.
Fixed in build # 108

---------------------

MISCELLANEOUS

Area Affected: Relative Mode
Symptom: Relative mode was going by the location of the mouse 
click, not the snapped location.
Fixed in build # 111

Area Affected: Edit | Move
Symptom: Wires were not rubberbanding when moving through-hole 
parts.
Fixed in build # 111

Area Affected: Help | What's New?
Symptom: Now works properly.
Fixed in build # 108

Area Affected: File | Open
Symptom: There was a problem reading 5.0 PCB files with drill 
tables which contained custom apertures as legends. This has been 
fixed.
Fixed in build # 108


             **** BUILD 96 - 105 ****

IMPORT

Area Affected: Import | CAD Data | PowerPCB
Symptom: Null vias were not being handled.
Fixed in build # 105

Area Affected: Import | CAD Data | PowerPCB
Symptom: Importing files with many route layers would cause a 
crash.
Fixed in build # 105

Area Affected: Import | CAD Data | GenCAD
Symptom: Components in a database were all being placed at 0,0.
Fixed in build # 105

Area Affected: Import | Autoimport
Symptom: Autoimport was missing aperture tables which used 
incorrect file extensions - we now scan every table with all 
our aperture formats, independent of the extension.
Fixed in build # 105

Area Affected: Import | HPGL
Symptom: After loading a gerber file and changing the units to 
metric, if an HPGL file was then loaded, the file came in much 
smaller than actual size.
Fixed in build # 105

Area Affected: Import | CAD Data | PADS
Symptom: Was crashing due to misinterpretation of Silk Top layer on import.
Fixed in build # 101

Area Affected: Import | HPGL
Symptom: HPGL import was assigning incoming dcodes that were 
already used, but undefined.
Fixed in build # 96

---------------------

EXPORT

Area Affected: Export | 274X
Symptom: Exporting certain custom apertures, which consisted of 
polygons with 50+ sides, would cause a crash.
Fixed in build # 96

---------------------

TEST FIXTURING

Area Affected: Bed-of-Nails Editor | Add | Test Points
Symptom: This function was disabled in 6.0. 
Fixed in build # 105

---------------------         

NC FUNCTIONALITY CHANGES

Area Affected: NC Editor Macros
Symptom: Ambiguities between querying the current tool table, 
versus a specific tool table, have been cleared up. 
Fixed in build # 105

Area Affected: Drill and Mill Queries
Symptom: Macro queries of NC Data were not working when the 
toolbar was turned off during the macro. 
Fixed in build # 105

Area Affected: Drill and Mill Queries
Symptom: The tool ref number wasn't being returned by the 
appropriate macro query.
Fixed in build # 105

Area Affected: Add | Mill Tabs
Symptom: Crash occurred on Win95, when user set the tab style to 
break tab. 
Fixed in build # 105

Area Affected: NC Editor | Edit | Change | Path Properties
Symptom: Was corrupting the Compensation Index on the mill path.
Fixed in build # 105

Area Affected: Export | Drill
Symptom: After a tool change, will always export both X and Y on 
the first drill hit with that tool.
Fixed in build # 105

Area Affected: Export | Drill
Symptom: Will always issue an X and a Y on both sides of a G85 
(drill slot) command.
Fixed in build # 105

Area Affected: Import | Mill
Symptom: Was not properly handling RnM02 followed by an M02.
Fixed in build # 105

Area Affected: Import | Drill
Symptom: Would sometimes place a drill hit at (0,0) when no such 
drill hit existed in the file.
Fixed in build # 105

Area Affected: Drill and Mill Paths
Symptom: NC Data paths were being reversed by File | Open, Edit | 
Copy, etc.
Fixed in build # 105

Area Affected: Tables | NC Tools
Symptom: Added the ability to sort the table by the tool export 
order, as in ver 5.0. 
Fixed in build # 105

Area Affected: Utilities | Gerber to Mill
Symptom: Undesired nubs on the mill path were being created by 
this function on certain databases. 
Fixed in build # 105

Area Affected: Import | Gerber
Symptom: Was allowing users to tag incoming layers as NC Data, 
even if they were gerber. 
Fixed in build # 105

Area Affected: Tables | Layers
Symptom: Would allow you to change a layertype to NC Data, but the 
data on the layer remained gerber, not NC data. 
Fixed in build # 105

Area Affected: Export | Cam350 Ver 5.0 Database
Symptom: When exporting a database to 5.0 format, if the file
had no drill data, the drill table was missing when opened in ver 
5.0. 
Fixed in build # 105

Area Affected: Export | Drill
Symptom: Was adding a compensation index to all drill tools above
#16.
Fixed in build # 101

Area Affected: Import | Drill
Symptom: Drill import was ignoring the Plated/Unplated option
button.
Fixed in build # 96

Area Affected: Export | Drill
Symptom: Drill data was not available for export if mill data was
present on the same NC layer.
Fixed in build # 96

Area Affected: Export | Drill | Excellon
Symptom: Reactivated the option to allow the user to export
Excellon in a precision other than the default of 2,4 (english)
and 3,3 (metric).
Fixed in build # 96

Area Affected: Export | Drill | Excellon
Symptom: G05 code is now only issued if the G00 code has been
issued (machine is in drill mode originally).
Fixed in build # 96

Area Affected: Export | Drill 
Symptom: NC tools with drill export orders set to 0 were causing a
crash. The order is now checked and user warned during the reading
of a PCB.
Fixed in build # 96

Area Affected: Step & Repeat Data
Symptom: Excellon step & repeat data was not being properly 
interpreted; this has been fixed.
Fixed in build # 96

Area Affected: Utilities | Gerber to Drill
Symptom: Step & repeat data was not being duplicated during gerber 
to drill.
Fixed in build # 96

Area Affected: Tables | NC Tools
Symptom: Using the tab key to exit a tool's size field caused the
tool reference number of the next tool (if unused) to disappear. 
Fixed in build # 96

Area Affected: Import | Drill
Symptom: Improved handling of mirrored step & repeat data.
Fixed in build # 96

Area Affected: Import | Drill Circle
Symptom: Diameter of drilled circles was incorrectly interpreted.
Fixed in build # 96

Area Affected: Export | Drill & Mill
Symptom: Export mill and drill commands played back during a Macro 
were issuing interactive warning messages to the user.
Fixed in build # 96

Area Affected: Export | Drill & Mill
Symptom: Warning message window was not responding to user 
"Cancel" input.
Fixed in build # 96

Area Affected: Export | Drill & Mill
Symptom: Multiple blank lines were being issued in the file.
Fixed in build # 96

---------------------

UTILITIES

Area Affected: Utilities | Clear Silkscreen
Symptom: Crashed if there was text on a layer where the text 
string had no characters in it.
Fixed in build # 105

Area Affected: Utilities | Draw to Flash
Symptom: Crashed under specific data conditions.
Fixed in build # 105

Area Affected: Utilities | Draw to Flash
Symptom: In interactive mode, if the units were set to metric the
command would add incorrectly sized pads.
Fixed in build # 105

Area Affected: Utilities | Draw to Flash
Symptom: When units were changed to metric, was replacing draws 
with incorrectly sized pads.
Fixed in build # 101

Area Affected: Utilities | Quick Part
Symptom: Application crashed, under certain conditions, during 
this function.
Fixed in build # 101

Area Affected: Utilities | Draw to Custom
Symptom: Raster polygons in certain databases could not be
selected by this function.
Fixed in build # 96

Area Affected: Utilities | Quick Part
Symptom: After picking the pins and giving a ref/des, the 
application would crash.
Fixed in build # 96

---------------------

ANALYSIS TOOLS

Area Affected: Analysis | Starved Thermals
Symptom: Added message to warn users that the check is performed using ON layers only.
Fixed in build # 105

Area Affected: Analysis | Negative Plane Thermal Conflicts
Symptom: This function is now available to all users with the DFF 
Option.
Fixed in build # 96

---------------------

MACROS

Area Affected: Database Analysis Queries
Symptom: Added macro controls on what data should be analyzed in 
order to improve performance.
Fixed in build # 105

Area Affected: Database Analysis Queries
Symptom: analyze_data_out_box@ was not ignoring data inside the 
box.
Fixed in build # 105

Area Affected: Macro Commands
Symptom: Changing a layer color, or turning a layer on or off, in 
a macro would result in the layername being erased.
Fixed in build # 101

Area Affected: DXF Macro Commands
Symptom: These commands are now fully functional for any user with 
the DXF Option.
Fixed in build # 96

---------------------

MISCELLANEOUS

Area Affected: Add | Polygon
Symptom: Some small outlines could not be filled using Area Fill 
(were being treated as islands).
Fixed in build # 105

Area Affected: File | Print
Symptom: Out of memory error was resulting when trying to plot 
using the HP 750C printer - application was searching for paper 
bins, even if they were empty in the printer.
Fixed in build # 105

Area Affected: Tables | Apertures
Symptom: Entering an aperture size in the last visible aperture on 
the screen, and then scrolling to the next screen, was causing the 
size value to be erased.
Fixed in build # 96

Area Affected: Redraw
Symptom: At a specific location and zoom level, redraw would 
crash.
Fixed in build # 96
