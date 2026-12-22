*DATA3010 Final Project - Kevin Roblero, November 27, 2026;

libname FinProj "/home/u64641912/DATA3010";
proc import 
	datafile ="/home/u64641912/DATA3010/GradRate_Dataset (1).xlsx"
	out =FinProj.grad_raw
	dbms=xlsx
	replace;
	getnames = yes;
run;

libname FinProj "/home/u64641912/DATA3010";
proc contents data=FinProj.grad_raw;
run;
*Assigning vars;

data FinProj.grad_data;
	set FinProj.grad_raw
	(rename = (
 'Institutions by State'n = Institution 
 'Male, All Races/Ethnicities, 202'n  = Male_All_24 
 'Female, All Races/Ethnicities, 2'n = Female_All_24 
 'Male, Hispanic or Latino, 2024 ('n = Male_Hisp_24 
 'Female, Hispanic or Latino, 2024'n = Female_Hisp_24  
 'Male, All Races/Ethnicities, 2_1'n = Male_All_23 
 'Female, All Races/Ethnicities,_1'n = Female_All_23 
 'Male, Hispanic or Latino, 2023 ('n = Male_Hisp_23 
 'Female, Hispanic or Latino, 2023'n = Female_Hisp_23
  )); 
  if missing (Institution) then delete;
*Categorical Var 1: School Type;

if index(upcase(Institution),'UNIVERSITY') > 0 then School_Type = 'University';
else if index(upcase(Institution), 'COLLEGE') > 0 then School_Type = 'College';
else School_Type = 'Other';

*Categorical Var 2: Baseline Female Grad Performance in 2023;

if Female_All_23 >= 70 then Prev_Female_Performance = 'High (>= 70%)';
else if Female_All_23 < 70 then Prev_Female_Performance = 'Low (<70%)';
else Prev_Female_Performance = 'Unknown';

*Created new categorical var from one quantitative var;

if Male_All_24 >= 75 then Grad_Level_Male24 = 'High (>=75%)';
else if 50 <= Male_All_24  and Male_All_24 < 75 then Grad_Level_Male24 = 'Medium (50-74%)';
else if not missing (Male_All_24) then Grad_Level_Male24 = 'Low (<50%)';
else Grad_Level_Male24 = 'Missing';

*Calculate the gap between All Races and Hispanic/Latino for the Poster;
*A positive number means All Races > Hispanic/Latino;

Male_Gap_24 = Male_All_24 - Male_Hisp_24;
Female_Gap_24 = Female_All_24 - Female_Hisp_24;
Male_Gap_23 = Male_All_23 - Male_Hisp_23;
Female_Gap_23 = Female_All_23 - Female_Hisp_23;

keep Institution School_Type
	Male_All_24 Female_All_24
	Male_Hisp_24 Female_Hisp_24
	Male_All_23 Female_All_23
	Male_Hisp_23 Female_Hisp_23
	Prev_Female_Performance
	Grad_Level_Male24
	Male_Gap_24 Female_Gap_24
	Male_Gap_23 Female_Gap_23;
run;

title "Table 1: Summary of Variables Studied in Dataset";
proc sql;
	select name as Variable_Name label="Variable Name",
	coalescec(label,name) as Var_Label label="Label",
	case when type='char' then 'Categorical' else 'Quantitative' end as General_Type label="General Type",
	case
	when upcase(name)='INSTITUTION' then 'Nominal(Identifier)'
	when upcase(name)='SCHOOL_TYPE' then 'Nominal'
	when type='char' then 'Ordinal'
	else 'Continuous'
	end as Specific_Type label="Specific Type",
	case
	when upcase(name)='INSTITUTION' then 'Text/Name'
	when type='char' then 'Categories'
	when index(upcase(name), 'GAP') > 0 then 'Percentage Points'
	else 'Percentage (%)'
	end as Measurement_Units label="Measurement Units"
	from sashelp.vcolumn
	where libname='FINPROJ' and memname='GRAD_DATA';
	quit;
	title;

title "Table 2: Overall Means for 2023 and 2024 (All Races vs Hispanic/Latino)";
proc means data=finproj.grad_data mean maxdec=2;
var Male_All_23 Male_Hisp_23 Female_All_23 Female_Hisp_23 Male_All_24 Male_Hisp_24 Female_All_24 Female_Hisp_24;
run;
title;

*Table 3: Hispanic/Latino Gaps by Institution Factor;
title "Table 3: Mean Graduation Rate Gaps (All Races - Hispanic) by School Type";
proc means data=finproj.grad_data mean maxdec=2;
class School_Type;
var Male_Gap_24 Female_Gap_24 Male_Gap_23 Female_Gap_23;
run;
title;

*Descriptive Stats;

title "Table 4: Descriptive Statistics for Categorical Variables";
proc freq data = finproj.grad_data order=freq;
tables School_Type Prev_Female_Performance/nocum;
run;
title;

title "Table 5: Descriptive Statistics for Quantitative Variables";
proc means data = finproj.grad_data n mean median std min q1 q3 qrange max maxdec=2;
var Male_All_24 Female_All_24 Male_Hisp_24 Female_Hisp_24;
run;
title;

*New categorical var exploration;
title "Table 6: Frequency of New Categorical Variable: Male Grad Level 2024";
proc freq data = finproj.grad_data;
tables Grad_Level_Male24;
run;
title;

*Multivariate Analysis;
title "Table 7: Crosstab of School Type and Male Grad Level";
proc freq data = finproj.grad_data;
	where Grad_Level_Male24 ne 'Missing';
	tables School_Type * Grad_Level_Male24 / chisq fisher;
run;
title;


title "Table 8: Summary Stats for Female Grad Rate by School Type";
proc means data=finproj.grad_data mean median std min max maxdec = 2;
class School_Type;
var Female_All_24;
run;
title;

title "Table 9: Stratified 95% Confidence Intervals";
proc means data = finproj.grad_data n mean std stderr clm alpha = 0.05 maxdec = 2;
class School_Type;
var Female_All_24;
run;
title;

title "Table 10: Pearson Correlation of Male vs Female Grad Rates (2024)";
proc corr data =finproj.grad_data;
var Male_All_24 Female_All_24;
run;
title;

 
title "Figure 1: Histograms of 2024 Overall Male and Female Graduation Rates";
proc sgplot data=finproj.grad_data;
histogram Male_All_24 / transparency=0.5 legendlabel="Male (2024)";
histogram Female_All_24 / transparency=0.5 legendlabel="Female (2024)";
density Male_All_24 / type=normal lineattrs=(color = blue) legendlabel= "Male Normal Curve";
density Female_All_24 / type=normal lineattrs=(color = pink) legendlabel="Female Normal Curve";
xaxis label="Graduation Rate (%)";
keylegend / location=inside position=topright across=1;
run;
title;

title "Figure 2: Boxplot for Quantitative Variables";
proc sgplot data=finproj.grad_data;
hbox Male_All_24;
hbox Female_All_24;
run;
title;

title "Figure 3: Distribution of Hispanic Female Grad Rates (2024)";
proc sgplot data=finproj.grad_data;
histogram Female_Hisp_24;
density Female_Hisp_24 / type=normal;
run;
title;

title "Figure 4: Overall Female vs Hispanic Female Grad Rates (2024)";
proc sgplot data = finproj.grad_data;
scatter x=Female_All_24 y=Female_Hisp_24;
reg x=Female_All_24 y=Female_Hisp_24;
run;
title;

title "Figure 5: Bar Chart of New Categorical Variable";
proc sgplot data = finproj.grad_data;
where Grad_Level_Male24 ne 'Missing';
vbar Grad_Level_Male24;
run;
title;


title " Figure 6: Clustered Bar Chart for School Type by Grad Level";
proc sgplot data = finproj.grad_data;
where Grad_Level_Male24 ne 'Missing';
vbar School_Type / group = Grad_Level_Male24 groupdisplay= cluster;
run;
title;


title "Figure 7: Boxplots of Female Grad Rate by School Type";
proc sgplot data = finproj.grad_data;
hbox Female_All_24 / category= School_Type;
run;
title;


title " Figure 8: Scatterplot of Male vs Female Grad Rates (2024)";
proc sgplot data=finproj.grad_data;
scatter x=Male_All_24 y = Female_All_24;
run;
title;
