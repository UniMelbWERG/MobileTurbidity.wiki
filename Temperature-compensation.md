# Summary of temperature compensation test results

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/klru/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/klru/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


NODE_ID | Sample | NTU | Min temp | Max temp | compensation slope | Method
-- | -- | -- | -- | -- | -- | --
SED | Tap Water | unknown (low) | 14.38 | 20.25 | -10.1 | continuous measurement over ~2 days
SED | YSI standard | 934 | 15.1 | 24.2 | -8.6 | measurements at 2 temperatures, 3 days apart
SED | YSI standard - diluted | 467 | 15 | 24.2 | -9.3 | measurements at 2 temperatures, 3 days apart
SED | YSI standard | 121 | 16.6 | 24.3 | -11.8 | measurements at 2 temperatures, 3 days apart
SED | YSI standard - diluted | 60.5 | 15.1 | 24.1 | -11.2 | measurements at 2 temperatures, 3 days apart
SED | RO water | 0 | 15.1 | 23.4 | -11 | measurements at 2 temperatures, 3 days apart
OUT | Tap Water | unknown (low) | 7.25 | 34.5 | -5.45 | continuous measurement over ~5 days in black bucket outside



</body>

</html>


## Node: SED tested with tap water from 28/8/2026 to 30/8/2026
Temperature range 14.4 - 20.3 degC, with both cooling and warming periods.
Linear relationship: -10.1 mV/degC

<img width="360" height="217" alt="image" src="https://github.com/user-attachments/assets/5c94de10-7af0-43d7-b1ec-418d7bfd7c15" />

## Node: OUT tested with tap water from 16/9/2026 to 21/9/2026
Temperature range 7.25 - 34.5 degC, with both cooling and warming periods.
Linear relationship: -5.45 mV/degC

<img width="443" height="231" alt="image" src="https://github.com/user-attachments/assets/4b23c0ea-068d-4721-aa9f-450d3edf4bda" />


For comparison:
Silva system: -11 mV/degC adopted (tested range from -8 to -15 for different concentrations)
Gisi system: -6 mV/degC

To test: compensation for high concentration sample

# Further temperature calibrations - Sept/ Oct 2026
* Followed standard procedure previously specified
* Used RO water/ tap water (NTU = 0), 121 NTU and 934 NTU standards
* Several runs over different days and temperatures ranging from 3-26 degrees C
* Here is the temperature response to the 3 turbidity standards for the IN node
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/a7c432df-c7de-402c-8f7b-e4df86cbc48b" />
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/1ac2cdc0-cc9c-4e5c-85f9-9f09de505c02" />
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/c80d6214-f19c-435e-80fa-f7bf0dad40b7" />

* Similar linear relationship to previous tests,
* - @ 0 NTU = -5.32 mV/degC
* - @ 121 NTU = -5.72 mV/degC
* - @ 934 NTU = -6.07 mV/degC
* However... the residual error for these relationships is relatively high
* - @ 0 NTU = 9.2mV
* - @ 121 NTU = 11.3mV
* - @ 934 NTU = 14.5mV
