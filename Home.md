Welcome to the ExampleTestCases wiki!
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/andre/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/andre/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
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
	{border:.5pt solid windowtext;}
.xl64
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Id | Title | Precondition | Tests steps | Expected   results | Status | Comments
-- | -- | -- | -- | -- | -- | --
0 | User   find event by specific place and category | - | 1. open to Calendar   tab | have moved to the   Calendar category on the website | passed |  
2.select “online” place in dropdown | find and choose   "online" in dropdown "place" | passed |  
3.select “QA” category in dropdown | find and choose   "QA" in dropdown "topic" | passed |  
4.go to the first event | moved to the first   element of the sample | passed |  
5.find  and  assertion"online" in event   info | event info have   "online" in text | passed |  
6.find  and  assertion"QA" in event info | event tags have   "QA" in text | passed |  
1 | check actually and exception   links | - | 1.open url   https://dou.ua/ | open website   https://dou.ua/ | passed |  
2. go to Job-table | have moved to the Job   category on the website | passed |  
3.select test values "QA" in dropdown menu | find and choose   "QA" in dropdown "category" | passed |  
4.select test values search "junior" in text box | write in textbox  tests value "junior" | passed |  
5. use active key "Enter" | click active key   "Enter" open all jobs | passed |  
6.assertions with links and actually links | all links from the   list actually, none are broken and direct to the right page | passed |  
2 | user write incorrect email | - | 1.open url   https://dou.ua/ | open website   https://dou.ua/ | passed |  
2.Click button "Вхід і реєстрація" | open EnterPage and   see loginDialog | passed |  
3.Choose and click option "за поштою" | open LoginPage | passed |  
4.Write wrong value in text box "Пошта" | write wrong value | passed |  
5.Write correct value in text box "Пароль" | write correct user   value | passed |  
6.use active key "Enter" | click active key, try   log in | passed |  
7.Visible text message "Неправильний пароль" | user cannot to   access  the profile and receive an   error message | passed |  
3 | edit user name and check   value in profile | autorisation test user on   https://dou.ua/ | 1.open url   https://dou.ua/ | open website   https://dou.ua/ | passed |  
2.Click button "Вхід і реєстрація" | open EnterPage and   see loginDialog | passed |  
3.Choose and click option "за поштою" | open LoginPage | passed |  
4.Write correct value in text box "Пошта" | write  correct user  value in textbox email | passed |  
5.Write correct value in text box "Пароль" | write correct user   value  in textbox password | passed |  
6.use active key "Enter" | click active key, try   log in | passed |  
7.Go to edit profile click button "Редагувати профіль" | click button and open   EditUserPage | passed |  
8.In text box set keys tests value name user | write "Latyshko   Andrei" in text box | passed |  
9. Click button "Зберегти" | save info | passed |  
10.Assertion user name in profile | values from tests   values  equals name profile | passed |  
4 | check the most biggest   company | - | 1.open url   https://dou.ua/ | open website   https://dou.ua/ | passed |  
2. go to Job-table | have moved to the Job   category on the website | passed |  
3. click to button "Топ-50" | move to page top 50   company | passed |  
4.Change and choose overlay on value "Січ 22" | choose value in the   the scroll bar on the value "Січ 22" | failed | not found elements,   maybe need use JS
5.check name first company | name company -   "EPAM Ukraine" | passed |  
5 | check  the list for the correct sequence of   elements | - | 1.open url   https://dou.ua/ | open website   https://dou.ua/ | passed |  
2. go to Job-table | have moved to the Job   category on the website | passed |  
3. click to button "Топ-50" | move to page top 50   company | passed |  
4.Save  technical staff all   company to list | saved successfully,   all 50 companies on the list | passed |  
5.Assertion this lists on descending value | the actual list has a   descending sequence | passed |  



</body>

</html>
