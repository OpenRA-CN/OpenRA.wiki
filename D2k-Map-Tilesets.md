# Dune 2k tilesets
The correct tileset for a mission can be found inside the `.MIS` file of the mission. Search for "BLOX". (except O5V1,H1V1,H1V2 -> see table). For multiplayer maps, see the second table.

There are seven tilesets: BLOXBASE, BLOXBAT, BLOXBGBS, BLOXICE, BLOXTREE, BLOXWAST, BLOXXMAS.

Remember to add .R8 (tileset format) to import a map correctly. Example (Mission 1 Atreides = A1V1):

`OpenRA.Utility.exe d2k --import-d2k-map A1V1.MAP BLOXTREE.R8`

[-> this is beeing fixed in the next release!]Unfortuantely, right now, due to the conversion tool there are some graphical tiling bugs on some maps (see table), so you have to fix those errors yourself within the map editor. You can look at the maps, how they should look [here](https://github.com/CH4Code/D2k-Campaign-Resources), but you cannot use the tileset fix for distribution of your maps (because the fix only works localy) or online play.

# Mission Tilesets:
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

# Multiplayer Map Tilesets:
<TABLE FRAME=VOID CELLSPACING=0 COLS=2 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=158><COL WIDTH=148></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=158 HEIGHT=20 ALIGN=RIGHT>map</TD>
			<TD WIDTH=148 ALIGN=LEFT>tileset</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY12.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBASE.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY10.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY3.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY4.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY5.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY6.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY7.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY8.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY9.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>3PLAY1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY3.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY4.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY5.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY6.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY7.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>6PLAY1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>6PLAY2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>8PLAY1.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>8PLAY2.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>8PLAY3.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>8PLAY4.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>8PLAY5.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>8PLAY6.MAP</TD>
			<TD ALIGN=LEFT>BLOXBGBS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY11.MAP</TD>
			<TD ALIGN=LEFT>BLOXTREE.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>6PLAY3.MAP</TD>
			<TD ALIGN=LEFT>BLOXWAST.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY13.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>2PLAY14.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY10.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY8.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>4PLAY9.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>6PLAY4.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
		<TR>
			<TD HEIGHT=20 ALIGN=RIGHT>6PLAY5.MAP</TD>
			<TD ALIGN=LEFT>BLOXXMAS.R8</TD>
		</TR>
	</TBODY>
</TABLE>