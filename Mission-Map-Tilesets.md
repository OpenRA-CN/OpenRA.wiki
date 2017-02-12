# Dune 2k mission tilesets
The correct tileset for a mission can be found inside the `.MIS` file of the mission. Search for "BLOX". (except O5V1,H1V1,H1V2 -> see table)

There are six tilesets: BLOXBASE, BLOXBAT, BLOXBGBS, BLOXICE, BLOXTREE, BLOXWAST.

Remember to add .R8 (tileset format) to import a map correctly. Example (Mission 1 Atreides = A1V1):

`OpenRA.Utility.exe d2k --import-d2k-map A1V1.MAP BLOXTREE.R8`

Unfortuantely, right now, due to the conversion tool there are some graphical tiling bugs on some maps (see table), so you have to fix those errors yourself within the map editor. You can look at the maps, how they should look [here](https://github.com/CH4Code/D2k-Campaign-Resources), but you cannot use the tileset fix for distribution of your maps (because the fix only works localy) or online play.

Here are all D2k mission tilesets:
<TABLE FRAME=VOID CELLSPACING=0 COLS=3 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=107><COL WIDTH=148></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=107 HEIGHT=20 ALIGN=LEFT>A1V1.MAP</TD>
			<TD WIDTH=148 ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A1V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A2V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A2V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A3V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A3V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A4V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXICE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A5V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A6V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A6V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A7V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A8V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A9V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>A9V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H1V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H1V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXWAST.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H2V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H2V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H3V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H3V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H4V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXWAST.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H5V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXICE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H6V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H6V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H7V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H8V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H9V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>H9V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O1V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXICE.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O1V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O2V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O2V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O3V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXICE.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O3V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O4V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O5V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O6V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O6V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXWAST.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O7V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXWAST.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=LEFT>O8V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBAT.R8</TD>
                        <TD ALIGN=LEFT>some errors</TD>
		</TR>
		<TR>
			 <TD HEIGHT=20 ALIGN=LEFT>O9V1.MAP</TD>
			<TD ALIGN=LEFT>BLOXICE.R8</TD>
                        <TD ALIGN=LEFT>ok</TD>
		</TR>
		<TR>
			 <TD HEIGHT=20 ALIGN=LEFT>O9V2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
                        <TD ALIGN=LEFT>many tile errors</TD>
		</TR>
	</TBODY>
</TABLE>